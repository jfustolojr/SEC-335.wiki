## 9/3/21 - Introductions and Passive Reconnaissance
* This week I configured my Kali Linux VM for remote desktop access via Google's Remote Desktop.
* Additionally, I created this repo.
* We talked in class about Passive Reconnaissance and how it differs from Active Reconnaissance.
There is quite a bit of gray space here, which we also explored.
## 9/10/21 - Host Discovery/Active Reconnaissance
* While we didn't label this section specifically as active reconnaissance, it is what we were performing
* I wrote three scripts this week (seen in [Host Discovery](https://github.com/jfustolojr/SEC-335/wiki/Host-Discovery)) to scan a list of target IPs and determine if there are any active systems within the range.
* While creating scripts, I discovered that our Kali VM does not allow user-created files to be executed. This can be easily changed with:
  * ```bash chmod -x *filename* ```
* nmap scans are only reliable/accurate if run through root or sudo. We attempted a scan of one system in class without root and it was reported as down even though it had accepted our ping earlier.
  * A good default nmap scan is -A. The OS detection is inaccurate, but it provides traceroute, script scanning, and version detection.