---
title: Put every file meant for the Windows VM on its Desktop
kind: convention
applies_when: when copying a file between the host and a Windows client or VM Desktop with scp
projects: all
evidence: 2026-12-09 0xdonniechu file transfer to Windows client
last_validated: 2026-12-09
status: active
---

Before choosing an `scp` command, identify which machine runs it and which machine should receive the file; `scp` source and destination are relative to that shell.
For a Linux host sending a file to the Windows VM, use the saved SSH alias and an explicit Windows Desktop path, such as `scp <file> "win11:C:/Users/Ramune/Desktop/"`, then compare hashes on both sides.
When the Windows client must pull a file from the Linux host, run `scp` in the Windows PowerShell session with the server as the source and `"$env:USERPROFILE\Desktop\<file>"` as the destination; `~/Desktop` is not a reliable PowerShell destination.
Confirm the file exists on the receiving Desktop and, when practical, compare its hash with the source.
Why: the same IP can identify the SSH server reached by the client, not the client's own machine, so copying in the opposite direction places the file on the wrong Desktop.
Do not download inside the VM with PowerShell or a browser while testing TLS: Windows then fetches roots and spoils the test.
