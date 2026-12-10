---
title: Start win11-dev with vm-start.sh as a service so no agent session owns QEMU
kind: gotcha
applies_when: when the Windows test VM powers off with no Windows Update or OOM cause, or a script starts `start_win11.sh` or QEMU from an agent's shell
match: start_win11\.sh|qemu-system-x86_64 -name win11-dev
projects: all
evidence: 2026-12-10 H2H-12 (VM off at 12:29:48 and 14:09:48, each in the same second as a Claude Code SessionEnd)
last_validated: 2026-12-10
status: active
---

Start the VM only with `~/vms/bin/vm-start.sh`; since 2026-12-10 it runs `start_win11.sh` as a transient systemd service (`systemd-run --user -p Type=oneshot -p RemainAfterExit=yes`), not a `--scope`.
Why: QEMU runs with `-daemonize`, so its parent exits and it is handed to the nearest subreaper. Under a scope that is the agent host (Orca's `orca-provider`), which kills its children when the session ends or compacts, and the VM loses power mid-job.
Signs: Windows logs Kernel-Power 41 and EventLog 6008 (unexpected shutdown) with no 1074; the host journal shows the `win11-vm-*` unit ending in the same second as the session's SessionEnd hook, with no OOM kill.
Confirm after a start: `pstree -s -p $(pgrep -x qemu-system-x86)` shows `systemd---systemd---qemu-system-x86`, with no agent process in between, and `systemctl --user list-units 'win11-vm-*'` lists a `.service`.
A VM still running from the old scope start keeps the old parent: stop it with `vm-stop.sh` under both locks, and start it again with the new script.
