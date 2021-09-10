We used three different modes of host discovery:
## Ping Sweeping
I created a bash script to scan through a list of target IPs.
```bash
for ip in $(seq 2 50); do

(ping 10.0.5.$ip -c 1 | grep "bytes from" | cut -d " " -f 4 | tr -d ":" &) >> output.txt
```
## Fping
I created another bash script for this, I then realized it could all be run as a one-line command.
```bash
fping -g -a -q 10.0.5.2 10.0.5.50 >> output.txt
```
## Nmap
After discovering that root access is required for an accurate scan, I used a one-line command this time.
```bash
sudo nmap -sn 10.0.5.2-50 --open | grep "10.0.5" | cut -d " " -f 5 >> output.txt
```