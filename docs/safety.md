# Safety model

What sparkfan can do to the machine: raise the fan RPM floor. Nothing else.

## Gates in the kernel module

- **Floor only.** Inner command 3 (cap) is not implemented. The EC can never be told to cool less than stock.
- **Clamped.** A requested floor is clamped into the EC-reported fan1 range (`caps`, fallback 1–13500). `max` resolves to fan1 max.
- **Serialized.** One EC exchange at a time (mutex).
- **Idle check.** No request is sent while the shared mailbox shows a pending exchange (`EBUSY`).
- **Busy is not a fault.** Service status 10 (EC mailbox busy) means the request was not taken. It is retried a few times inside the call, then returned as `EBUSY`. It never latches.
- **Echo check.** The reply must repeat outer, inner and rpm with status 0, else `EPROTO`.
- **Page restore.** The shared page is snapshotted before and restored after every exchange, on fault paths too; a failed restore latches.
- **Fault latch.** FF-A transport failure, any other non-zero service status, or reply timeout latches `fault`; the device then refuses all requests until the module is reloaded, ideally after a power cycle. EC state after a fault is unknown by design.
- **Shared partition.** Since linux-nvidia 7.0.0-1022 the kernel's `nvidia-ffa-ec` driver also sends ACPI requests to this partition. The module works next to it, treats a busy partition as `EBUSY`, and refuses to load if any other driver owns the partition.
- **Silent load/unload.** No EC traffic on probe or remove.
- **Reserved page check.** Refuses to map ns_shm0 if the kernel owns that page.

## Gates in the daemon

- Stock curve (floor auto) below the first curve point; default `75:6000,80:9000,85:13500` on the hottest of board zones / GPU.
- Temperature is EMA-smoothed (τ 20 s) before any decision, so load gaps do not register.
- Immediate on the way up. Down only after 5 °C hysteresis *and* 60 s of sustained low temperature, so load gaps do not flap the fan.
- A busy EC (`EBUSY`) leaves the floor as it was and the same request goes out again on the next poll.
- Exits with status 2 on a latched fault instead of retrying. `sparkfan.service` restarts the daemon after 5 s on any other exit, and not at all on status 2.

## What is not covered

- A fault that latches while a floor is raised leaves that floor in force: the gate refuses the request that would lower it. Reload the module (ideally after a power cycle) and run `sparkfan auto`, or power cycle, which resets the EC to its stock curve.
- Tachometer readback comes from EC telemetry words 2/3 (`sparkfan status` → `rpm fan0 .. fan1 ..`), verified on one unit; `floor` itself is the last acknowledged request.
- Fan wear: a permanent high floor is more runtime. Choose the lowest floor that keeps temperatures where you want them.
- The EC's own protections (100 % clamp, thermal trips) stay in force underneath.
