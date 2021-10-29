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
## 9/17/21 - DNS
* Apparently, we missed a lab during week 2 and we spent the first thirty minutes this class trying to come up with a [port scanning](https://github.com/jfustolojr/SEC-335/blob/main/week3/portscanner2.sh) script that we would have already had the template for if we had completed the lab. This provided some entertaining discussions and frustration :)
* Our major class activity involved writing a bunch of bash scripts or one-liners to initiate and manipulate [DNS lookups](https://github.com/jfustolojr/SEC-335/blob/main/week3/dns-resolver.sh) or a DNS Zone Transfer (I'll add a link once I research and figure out how this works, exactly).
  * Some of the one-liners involved ```grep``` along with regular expressions to format command outputs. I'm a big fan of regex so I found this section of the activity the most enjoyable.

## 9/24/21 - cupcake.shire.local

## 10/1/21 - Password Guessing

## 10/8/21 - Password Cracking

## 10/15/21 - Home Lab
CentOS will come with two files, DVD1 and DVD2. DVD1 we use because its less intensive. Install DVD2 "If you want the kitchen sink"

## 10/29/21 - Reverse Shells
* This week we created multiple reverse shells using different tools and creating our own
  * weevely is my preferred tool as it obfuscates commands run and their outputs
* There are multiple ways to execute python3 scripts or one-liners to accomplish a reverse shell.
  * However, many of them (including the one I tried to create) had a syntax error when I entered my listener's IP which Quentin and I could not figure out.
* Windows Defender actually did something good by blocking my attempt at creating a backdoor. I had to actively turn off Windows Defender to get the command to work.