# Ticket 3 — The intern cannot see the shared folder

## Team and roles
| Name | Group | Role |
|---|---|---|
| Imanbayeva Daiana | 5 | ran the Ubuntu VM and wrote its transcript |
| Tamerlan Isayev | 5 | ran the Windows VM and wrote its transcript|
| Asanaly Yernazarov | 5 | wrote README and explanation.md, collected evidence files |

All three of us can explain every row of both transcripts.

## 1. What was asked
> “The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting.” — Madina S. (Accounts)

## 2. What was actually needed
The message says “the internet is broken”, but that was wrong for both machines. On Windows the network adapter was switched off. On Ubuntu the internet worked by IP address and only some names were redirected. So “both computers have the problem” hid **two different faults**, and the intern's words pointed at the wrong layer.

The message left out what the error says, which resource the intern tries to open, and on which computer. In its place we assumed that the “shared folder” means any network resource, so the target was: each machine reaches the internet, resolves names, and still does after a restart. There is no file server in the brief, so we did not test a real share.

What the message did tell us: “it was working on Friday” means something changed; “my machine is fine” means the network is fine and the problem is in these two machines.

## 3. What we did
Transcripts: [Windows](transcript-windows.md) · [Ubuntu](transcript-linux.md)

**Path.** We checked one layer at a time from the bottom: adapter, address, route, gateway, internet by IP, names, the hosts file. Each result decided the next command.

**Windows.** Root cause: the Ethernet adapter was disabled (`Admin State: Disabled`). Fix: enabled it with `netsh`. After a reboot the gateway, 8.8.8.8 and google.com answered.

**Ubuntu.** Adapter, address, route, gateway and internet by IP were fine. Root cause: extra lines in `/etc/hosts` sent google.com, github.com and other names to 10.255.255.1, which does not exist. Fix: deleted those lines. After a reboot they did not come back and google.com answered.

**Which shell made the fault easier to find.** Windows CMD: one command, `netsh interface show interface`, showed the word `Disabled`. In bash we had to rule out five layers before the fault appeared, because the interface looked healthy. The reason is that `ip` commands show what is configured on the interface, while the fault was in a text file that no network command prints.

**Decisions and alternatives.**
- *Order of checks.* We did not start with DNS, although the error mentioned names. Alternative: test names first. Trade-off: it would have been faster on Ubuntu, but on Windows it would have sent us to the wrong layer. Checking from the bottom cost more commands and let us rule out the layers below.
- *Ubuntu fix.* We deleted only the lines with 10.255.255.1 after saving a copy. Alternative: replace the whole file with a default one. Trade-off: replacing is simpler but could remove entries someone needs; deleting only the wrong lines keeps the rest, but relies on our reading of what is wrong, so we kept `hosts-broken.txt` to compare.
- *No snapshot restore.* We did not return to the snapshot `before-ticket3`: it would have removed the fault together with the evidence of what it was, and the brief says that hides the fault.
- *Windows fix.* We used `netsh` instead of the settings window. Trade-off: the settings window is easier to find, but its result can only be shown with screenshots, and `netsh` leaves text.

**Verification.** After each fix we rebooted the machine and repeated the tests: gateway, an IP on the internet, a name. The results are in `win-05-after-reboot.txt` and `linux-10-after-reboot.txt`.

## 4. Evidence
| File | What it proves |
|---|---|
| [windows-before-fault](evidence/windows-before-fault.txt) | Windows had internet before the fault |
| [linux-before-fault](evidence/linux-before-fault.txt) | Ubuntu had internet before the fault |
| [win-01-adapter](evidence/win-01-adapter.txt) | the Windows adapter was disabled |
| [win-02-ping-before-fix](evidence/win-02-ping-before-fix.txt) | nothing could be sent before the fix |
| [win-03-ping-after-fix](evidence/win-03-ping-after-fix.txt) | enabling the adapter fixed it |
| [win-04-ping-name](evidence/win-04-ping-name.txt) | names resolve after the fix |
| [win-05-after-reboot](evidence/win-05-after-reboot.txt) | the Windows fix survives a reboot |
| [linux-01-link](evidence/linux-01-link.txt) | the Ubuntu adapter was up |
| [linux-02-addr](evidence/linux-02-addr.txt) | address and mask were correct |
| [linux-03-route](evidence/linux-03-route.txt) | the default route existed |
| [linux-04-gateway](evidence/linux-04-gateway.txt) | the gateway answered |
| [linux-05-internet](evidence/linux-05-internet.txt) | internet by IP worked |
| [linux-06-name](evidence/linux-06-name.txt) | google.com went to a wrong address |
| [linux-07-hosts](evidence/linux-07-hosts.txt) | the hosts file had extra lines |
| [hosts-broken](evidence/hosts-broken.txt) | copy of the broken hosts file, kept for comparison |
| [linux-08-hosts-fixed](evidence/linux-08-hosts-fixed.txt) | the extra lines were removed |
| [linux-09-name-fixed](evidence/linux-09-name-fixed.txt) | the name works after the fix |
| [linux-10-after-reboot](evidence/linux-10-after-reboot.txt) | the Ubuntu fix survives a reboot |

## 5. What I would do differently
Two dead ends cost time. I mistyped a command (`ggoogle.com` and `/txt` instead of `.txt`), so one test did not run and its file was not saved. Then I ran `tee` without `-a`, and the gateway result was overwritten, so I had to repeat that ping. Next time, I would write each command in the transcript before running it, and use `tee -a` from the second command. On Ubuntu, if an IP address answers but a name does not, I would check `/etc/hosts` first.
