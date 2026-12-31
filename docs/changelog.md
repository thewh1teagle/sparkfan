# Changelog

## 2026-12-31

- **Works on linux-nvidia 7.0.** Since 7.0.0-1022 the kernel's built-in `nvidia-ffa-ec` driver owns the EC partition and
  cannot be unbound, so `sparkfan.ko` loaded but created no gate and the daemon exited with "sparkfan gate not found".
  The module now uses the partition without binding to it. The sysfs paths, the CLI and the service are unchanged.
- A partition that is busy with a request from the kernel is reported as `EBUSY` and retried. It no longer latches a fault.
- The module refuses to load if any other driver owns the partition.
- Loaded and tested on 7.0.0-1028. Also builds for 6.17.0-1008, not loaded there.

**Upgrade:** rebuild and install the module again, as after every kernel update.

## 2026-12-16

- A busy EC mailbox no longer latches a fault (#1).
