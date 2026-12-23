# Transcript — Windows (lab02-windows)

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `netsh interface show interface` | Ethernet Enabled, Connected | Disabled, Disconnected ([win-01-adapter](evidence/win-01-adapter.txt)) | the adapter is switched off |
| `ping 8.8.8.8` | fails | General failure, 100% loss ([win-02-ping-before-fix](evidence/win-02-ping-before-fix.txt)) | nothing can be sent |
| `netsh interface set interface "Ethernet" admin=enabled` | adapter turns on | no error | fix applied |
| `netsh interface show interface` | Enabled, Connected | Enabled, Connected | the adapter is on |
| `ping 8.8.8.8` | 4 replies | 4 replies, 0% loss ([win-03-ping-after-fix](evidence/win-03-ping-after-fix.txt)) | the disabled adapter was the cause |
| `ping google.com` | 4 replies | 4 replies ([win-04-ping-name](evidence/win-04-ping-name.txt)) | names resolve |
| `shutdown /r /t 0` | VM restarts | restarted | needed to check that the fix stays |
| `netsh interface show interface` | Enabled | Enabled, Connected ([win-05-after-reboot](evidence/win-05-after-reboot.txt)) | the fix survives a reboot |
| `ping 10.0.2.1` | 4 replies | 4 replies, 0% loss ([win-05-after-reboot](evidence/win-05-after-reboot.txt)) | gateway reachable |
| `ping 8.8.8.8` | 4 replies | 4 replies, 0% loss ([win-05-after-reboot](evidence/win-05-after-reboot.txt)) | internet reachable |
| `ping google.com` | 4 replies | 4 replies, 0% loss ([win-05-after-reboot](evidence/win-05-after-reboot.txt)) | names resolve |
