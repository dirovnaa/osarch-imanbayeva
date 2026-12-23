# Ticket 3 — The intern cannot see the shared folder

## Team and roles
| Name | Group | Role |
|---|---|---|
| Imanbayeva Daiana | 5 | [what you did, e.g. ran the Ubuntu VM and wrote its transcript] |
| Tamerlan Isayev | 5 | [e.g. ran the Windows VM and wrote its transcript] |
| Asanaly Yernazarov | 5 | [e.g. wrote README and explanation.md, collected evidence files] |

## 1. What was asked
> “The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting.” — Madina S. (Accounts)

## 2. What was actually needed
Both new machines had to reach the network and resolve names again, also after a restart. “It was working on Friday” means something changed; “my machine is fine” means the problem is in these two machines. “The internet is broken” was not exact: on Ubuntu the internet worked by IP address. The message gave no error text and no server name. We assumed the shared folder stands for any network resource, so we did not test a real share.

## 3. What I did
[Windows transcript](transcript-windows.md) · [Ubuntu transcript](transcript-linux.md)

**Windows.** Cause: the Ethernet adapter was disabled. Fix: enabled it with `netsh`. After reboot the gateway, 8.8.8.8 and google.com answered.

**Ubuntu.** Adapter, address, route, gateway and internet by IP were fine. Cause: extra lines in `/etc/hosts` sent google.com, github.com and other sites to 10.255.255.1. Fix: removed those lines. After reboot the lines did not return and google.com answered.

**Which shell was easier.** CMD on Windows: the first command, `netsh interface show interface`, showed the word `Disabled`. In bash we had to rule out five layers before the fault appeared.

## 4. Evidence
| File | What it proves |
|---|---|
| [windows-before-fault](evidence/windows-before-fault.txt) | Windows worked before the fault |
| [linux-before-fault](evidence/linux-before-fault.txt) | Ubuntu worked before the fault |
| [win-01-adapter](evidence/win-01-adapter.txt) | Windows adapter was disabled |
| [win-02-ping-before-fix](evidence/win-02-ping-before-fix.txt) | nothing could be sent |
| [win-03-ping-after-fix](evidence/win-03-ping-after-fix.txt) | enabling the adapter fixed it |
| [win-04-ping-name](evidence/win-04-ping-name.txt) | names resolve after the fix |
| [win-05-after-reboot](evidence/win-05-after-reboot.txt) | the Windows fix survives a reboot |
| [linux-01-link](evidence/linux-01-link.txt) | Ubuntu adapter was up |
| [linux-02-addr](evidence/linux-02-addr.txt) | address and mask were correct |
| [linux-03-route](evidence/linux-03-route.txt) | default route existed |
| [linux-04-gateway](evidence/linux-04-gateway.txt) | gateway answered |
| [linux-05-internet](evidence/linux-05-internet.txt) | internet by IP worked |
| [linux-06-name](evidence/linux-06-name.txt) | google.com went to a wrong address |
| [linux-07-hosts](evidence/linux-07-hosts.txt) | the hosts file had extra lines |
| [hosts-broken](evidence/hosts-broken.txt) | copy of the broken hosts file |
| [linux-08-hosts-fixed](evidence/linux-08-hosts-fixed.txt) | the extra lines were removed |
| [linux-09-name-fixed](evidence/linux-09-name-fixed.txt) | the name works after the fix |
| [linux-10-after-reboot](evidence/linux-10-after-reboot.txt) | the Ubuntu fix survives a reboot |

## 5. What I would do differently
I would save each command to the file correctly the first time: a typo (`ggoogle.com`, `/txt`) and a missing `-a` with `tee` cost repeat runs. On Ubuntu, when an IP address answers but a name does not, I would check `/etc/hosts` first.
