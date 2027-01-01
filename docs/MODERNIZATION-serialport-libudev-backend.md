# Linux serial enumeration without libudev

Finding: `Flea-Flash GH:serialport-libudev-backend:unmaintained-library`.

## Current state

On Linux, serialport enumerates ports through its default `libudev` feature.
That feature builds on the `libudev` 0.3.0 and `libudev-sys` 0.1.4 FFI crates.
flea-flash and fleascope-rs 1.1.0 both enable it:

```
$ cargo tree --locked -i libudev -e features
libudev v0.3.0
└── libudev feature "default"
    └── serialport v4.10.1
        ├── serialport feature "default"
        │   └── fleascope-rs v1.1.0
        └── serialport feature "libudev"
```

(Output trimmed. This is after the flea-flash commit below. Before it, flea-flash
also pulled in `serialport feature "default"` itself.)

Maintenance status, checked against crates.io and GitHub on 2026-12-23:

| crate         | newest | published  | repository last pushed |
|---------------|--------|------------|------------------------|
| `libudev`     | 0.3.0  | 2021-01-17 | 2021-01-17 (`dcuddeback/libudev-rs`)  |
| `libudev-sys` | 0.1.4  | 2018-01-07 | 2024-02-28 (`dcuddeback/libudev-sys`, newest commit dated 2021-01-17, no release since 0.1.4) |

Neither crate is archived and RustSec has no advisory for either. This is a
maintenance risk, not a known vulnerability. Practical costs today:

- Every Linux CI job (`clippy`, `msrv`, `test`, `doc` in `ci.yml`, and `mutants`
  in `mutants.yml`, five steps in all) runs
  `apt-get install libudev-dev`. The `ubuntu-24.04` runner image ships
  `pkg-config` but not `libudev-dev`.
- Building needs `libudev.pc`. Without it, `libudev-sys`'s build script panics
  with "The system library `libudev` required by crate `libudev-sys` was not
  found" (reproduced with `PKG_CONFIG_LIBDIR=/nonexistent`).
- The glibc binary links `libudev.so.1` (`ldd target/debug/flea-flash`).

## Target state

serialport is built with `default-features = false` in both crates. On glibc
Linux, `available_ports()` then scans `/sys/class/tty`. For USB ports it reads
`idVendor`, `idProduct`, `serial`, `product` and `manufacturer` from the USB
device's sysfs directory (`read_usb_port_info` in serialport 4.10.1
`src/posix/enumerate.rs`; added in serialport-rs PR #220, merged 2024-10-14).
musl targets already use this scanner unconditionally: serialport gates its
libudev code on `not(target_env = "musl")`. macOS (IOKit) and Windows (SetupAPI)
do not change.

## Done in this branch

- flea-flash `Cargo.toml`: `serialport = { version = "4.8.1", default-features = false }`.
  Cargo.lock does not change, and nothing changes at runtime yet, because
  fleascope-rs still turns on serialport's default features.

Verified with a throwaway copy of fleascope-rs 1.1.0 whose serialport dependency
has `default-features = false`. flea-flash was built against it with
`--config 'patch.crates-io.fleascope-rs.path="…"'`, outside this worktree:

| check | result |
|-------|--------|
| `cargo tree -i libudev` | `package ID specification 'libudev' did not match any packages` |
| `cargo tree \| wc -l` | 75 lines (81 with the committed lock) |
| `cargo test` | 18 passed |
| `cargo clippy --all-targets` | clean |
| `RUSTDOCFLAGS=-D warnings cargo doc --no-deps` | clean |
| `cargo +1.95 check --all-targets` (MSRV) | clean |
| `PKG_CONFIG_LIBDIR=/nonexistent cargo test` | 18 passed; the committed tree fails in `libudev-sys`'s build script |
| `ldd target/debug/flea-flash \| grep udev` | nothing; the committed tree links `libudev.so.1` |

## Remaining steps, in order

1. **fleascope-rs**: in `Cargo.toml`, change
   `serialport = "4.10.1"` to `serialport = { version = "4.10.1", default-features = false }`
   and release. Master is 27 commits past `v1.1.0` and includes breaking
   commits (`feat!: Adapt to firmware 4.0`, `fix!: return errors from
   IdleFleaScope::teardown`, `feat!: remove ProbeType …`), so a release from
   master is 2.0.0. You can either:
   - (recommended) release **1.1.1** from `v1.1.0` with only this line changed.
     It changes no fleascope-rs API, so flea-flash needs only
     `cargo update -p fleascope-rs`; or
   - ship it in 2.0.0 and move flea-flash to the 2.x API in the same pass.
2. **flea-flash**: `cargo update -p fleascope-rs`. Confirm that
   `cargo tree --locked -i libudev` no longer matches.
3. **flea-flash CI**: delete the five `libudev-dev` apt steps: `clippy`,
   `msrv`, `test` (the `if: runner.os == 'Linux'` step) and `doc` in `ci.yml`,
   and `mutants` in `mutants.yml`. Do this in the same PR as step 2. Before
   step 2 the build needs the headers.
4. Hardware acceptance check below, on glibc Linux, before merging step 2.

## Hardware acceptance check

The two backends read the same USB descriptors from different places. Plug in
a FleaScope, find its node (`/dev/ttyACM*` or `/dev/ttyUSB*`), and compare:

```sh
dev=ttyACM0   # adjust
# What the libudev backend reads:
udevadm info -q property -n /dev/$dev | grep -E '^ID_(VENDOR_ID|MODEL_ID|SERIAL_SHORT|MODEL_ENC|MODEL|MODEL_FROM_DATABASE)='
# What the sysfs backend reads (the USB device is the parent of the interface,
# or the grandparent of usb-serial ports such as FTDI's ttyUSB):
d=$(readlink -f /sys/class/tty/$dev/device)
[ -f "$d/../idVendor" ] && d="$d/.." || d="$d/../.."
for f in idVendor idProduct serial product; do printf '%s=%s\n' $f "$(cat $d/$f)"; done
```

Then build the binary before and after step 2. Run each one up to the
confirmation prompt and answer `n`, so nothing is flashed:

```sh
echo n | ./flea-flash-old some-valid.hex   # and with -n "<name>"
echo n | ./flea-flash-new some-valid.hex
```

Both must print the same `Target device: <name> on <port>`.

## What changes, and for whom

- **`--name` with underscores (Linux only).** The libudev backend runs
  `udev_restore_spaces`, which turns every `_` in the product string into a
  space (serialport `enumerate.rs`, `udev_property_encoded_or_replaced_as_string`).
  The sysfs backend returns the descriptor unchanged, as macOS and Windows
  already do. A FleaScope named `my_scope` shows up today on Linux as
  `my scope` and must be selected with `-n "my scope"`. After the change it is
  `my_scope` on every OS. Scripts that pass the space form on Linux would stop
  matching. Names without `_` are unaffected.
- **Serial numbers.** udev's `ID_SERIAL_SHORT` replaces whitespace and some
  punctuation. sysfs returns the raw descriptor, trimmed. flea-flash compares
  serial numbers only with others from the same enumeration backend
  (`fleascope_candidates` / `reselect_port`), and it neither prints them nor
  takes them as input. A different format therefore changes nothing for
  flea-flash.
- **No hwdb fallback.** If the device has no product string, the libudev
  backend falls back to `ID_MODEL_FROM_DATABASE`, and the sysfs backend returns
  `None`. fleascope-rs skips ports with no product either way, so a FleaScope
  that reports its own product string (the name it is matched by) is
  unaffected. The `udevadm` check above shows whether `ID_MODEL_ENC` is set.
- **Missing `/sys/class/tty`.** The sysfs scanner `expect()`s it
  (serialport-rs#382, still open), so it panics where the libudev backend would
  return an error. That only happens in unusual containers or chroots without
  `/sys`, and flash hardware is not reachable there anyway.
- **Stray ports.** serialport's README warns that the sysfs backend "may return
  ports that don't exist physically". fleascope-rs keeps only FleaScope VID/PID
  pairs, and flea-flash then performs a terminal handshake, so stray ports are
  filtered out.

## Effort and recommendation

Effort: one line plus a patch release in fleascope-rs. In flea-flash, a lock
update and five deleted CI steps. Then about ten minutes of hardware checks.
Rollback: revert the two `Cargo.toml` lines (and restore the CI steps).

Recommendation: do it, preferably as fleascope-rs 1.1.1. It also removes the
only shared-library dependency beyond glibc/libgcc from a Linux release
artifact.
