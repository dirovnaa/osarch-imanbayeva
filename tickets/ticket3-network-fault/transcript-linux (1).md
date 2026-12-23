# Transcript — Ubuntu (lab01-ubuntu)

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `ip link` | enp0s3 is UP | state UP ([linux-01-link](evidence/linux-01-link.txt)) | adapter is fine, check the address |
| `ip addr` | 10.0.2.4/24 | 10.0.2.4/24, dynamic ([linux-02-addr](evidence/linux-02-addr.txt)) | address and mask are fine |
| `ip route` | default via 10.0.2.1 | default via 10.0.2.1 ([linux-03-route](evidence/linux-03-route.txt)) | route is fine |
| `ping -c 4 10.0.2.1` | 4 replies | 4 replies, 0% loss ([linux-04-gateway](evidence/linux-04-gateway.txt)) | gateway reachable |
| `ping -c 4 8.8.8.8` | 4 replies | 4 replies, 0% loss ([linux-05-internet](evidence/linux-05-internet.txt)) | internet by IP works |
| `ping -c 4 ggoogle.com 2>&1 \| tee evidence/linux-06-name/txt` | replies, saved to file | replies, but "No such file or directory" | **dead end:** two typos, google.com was not tested |
| `ping -c 4 google.com` | 4 replies | resolved to 10.255.255.1, 100% loss ([linux-06-name](evidence/linux-06-name.txt)) | the name points to a wrong address |
| `cat /etc/hosts` | only local lines | extra 10.255.255.1 lines for google.com, github.com and others ([linux-07-hosts](evidence/linux-07-hosts.txt)) | this is the cause |
| `ls` | no t3-linux.sh | no t3-linux.sh | the script ran and deleted itself |
| `sudo cp /etc/hosts evidence/hosts-broken.txt` | backup saved | saved ([hosts-broken](evidence/hosts-broken.txt)) | proof of the broken file |
| `sudo sed -i '/10.255.255.1/d' /etc/hosts` | wrong lines removed | no error | fix applied in the config file itself |
| `cat /etc/hosts` | no 10.255.255.1 | lines removed ([linux-08-hosts-fixed](evidence/linux-08-hosts-fixed.txt)) | file is clean |
| `ping -c 4 google.com` | 4 replies | 4 replies, 0% loss ([linux-09-name-fixed](evidence/linux-09-name-fixed.txt)) | the hosts entries were the cause |
| `sudo reboot` | VM restarts | restarted | needed to check that the fix stays |
| `ping -c 4 10.0.2.1` | 4 replies | 4 replies, 0% loss | gateway reachable after reboot |
| `ping -c 4 8.8.8.8 \| tee (without -a)` | added to the file | replies, but the file was overwritten | **my mistake:** the gateway result was lost |
| `ping -c 4 8.8.8.8` | 4 replies | 4 replies, 0% loss ([linux-10-after-reboot](evidence/linux-10-after-reboot.txt)) | internet reachable |
| `ping -c 4 google.com` | 4 replies | 4 replies, 0% loss ([linux-10-after-reboot](evidence/linux-10-after-reboot.txt)) | names resolve |
| `cat /etc/hosts` | no 10.255.255.1 | no such lines ([linux-10-after-reboot](evidence/linux-10-after-reboot.txt)) | the fix survives a reboot |
| `ping -c 4 10.0.2.1` | 4 replies | 4 replies, 0% loss ([linux-10-after-reboot](evidence/linux-10-after-reboot.txt)) | repeated to restore the lost result |
