# Lab 7 — CLI dojo
Pair: Daiana Imanbayeva + Temirlan Yermukhan · Started: 04:11 PM (7 Dec 2026)

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the full path of the current folder | `cd` | 04:14 PM |
| 2 | Create C:\dojo\a\b\c with one command | `mkdir C:\dojo\a\b\c` | 04:15 PM |
| 3 | Write today's date into C:\dojo\info.txt | `date /t > C:\dojo\info.txt` | 04:16 PM |
| 4 | Add the computer name to the end of that file, print the file | `hostname >> C:\dojo\info.txt` then `type C:\dojo\info.txt` | 04:16 PM |
| 5 | Print home folder and computer name from environment variables | `echo %USERPROFILE%` and `echo %COMPUTERNAME%` | 04:16 PM |
| 6 | List every .exe in System32 starting with "net" | `dir C:\Windows\System32\net*.exe` | 04:17 PM |
| 7 | Count the .dll files in System32 | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` (result: 3441) | 04:18 PM |
| 8 | Show only IPv4 address and default gateway lines | `ipconfig \| findstr "IPv4 Gateway"` | 04:18 PM |
| 9 | Show the MAC address | `getmac` | 04:18 PM |
| 10 | Ping the default gateway exactly two times | `ping -n 2 10.0.2.1` | 04:20 PM |
| 11 | IP address of ubuntu.com and which DNS server answered | `nslookup ubuntu.com` (answered by dns.google, 8.8.8.8) | 04:22 PM |
| 12 | Route to 8.8.8.8 without name lookups | `tracert -d 8.8.8.8` | 04:22 PM |
| 13 | Which PID is listening on port 135 | `netstat -ano \| findstr :135` (PID 584) | 04:23 PM |
| 14 | Turn that PID into a program name | `tasklist /fi "PID eq 584"` (svchost.exe) | 04:25 PM |
| 15 | Start Notepad, then end it from the command line | `start notepad` then `taskkill /f /im notepad.exe` | 04:30 PM |
| 16 | List every svchost.exe with its services | `tasklist /svc /fi "imagename eq svchost.exe"` | 04:27 PM |
| 17 | Files in C:\Windows\Logs (and below) changed in the last 7 days | `forfiles /P C:\Windows\Logs /S /D +11/30/2026` | 04:34 PM |
| 18 | When the machine last booted (Administrator) | `systeminfo \| findstr /C:"Boot Time"` (4:05:02 PM) | 04:43 PM |
| 19 | Mirror C:\dojo to C:\dojo-copy, skip *.txt, write a log | `robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:%USERPROFILE%\dojo-copy.log` | 04:41 PM |
| 20 | Check protected system files without repairing (Administrator) | `sfc /verifyonly` | 04:48 PM |

Result of 20: "Windows Resource Protection did not find any integrity violations" — no protected system file is damaged; nothing was repaired because /verifyonly only checks.

## Read the help
- 17: `forfiles /?` — `/P` sets the folder to start in, `/S` goes into subfolders, `/D +date` selects files changed on or after that date (format MM/dd/yyyy; I used 11/30/2026 = 7 days before 12/07/2026).
- 19: `robocopy /?` — `/MIR` mirrors a directory tree, `/XF` excludes files by name or wildcard (`*.txt`), `/LOG:file` writes the output to a log file.

## Five hardest
evidence/output-for-five-hardest.txt — output of challenges 7, 14, 15, 17 and 19, made with `>>`.
The evidence file was collected in a separate run right after the timed session (around 04:50 PM), so its timestamps are later than the times in the table. For 19 it was run without `/LOG` (with `/LOG` robocopy writes nothing to the console, so `>>` would capture nothing); "Copied 0" is because C:\dojo-copy was already mirrored during the session.

## What did not work the first time
- 14: I typed `tacklist` by mistake, Windows said it is not a recognized command; I retyped `tasklist`.
- 15: `taskkill /im notepad.exe` failed ("can only be terminated forcefully"); it worked with the `/f` switch.
- 19: the first run with `/LOG:C:\dojo-copy.log` failed with "Access is denied" (a normal user cannot create files in C:\); I moved the log to `%USERPROFILE%` and it worked.
- 17: in the normal window, some subfolders of C:\Windows\Logs gave "Access is denied"; the command still listed all the other files.
- The Administrator window opened as PowerShell; I typed `cmd` to get the Command Prompt.

## AI use
Claude (Anthropic) — I used it as a helper during the lab: it gave me the commands for most challenges and explained errors, and it formatted this README. For 17 and 19 it told me where to look in the help pages, and I read `forfiles /?` and `robocopy /?` myself and ran the commands in the Windows guest.
