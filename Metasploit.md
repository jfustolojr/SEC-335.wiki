A database full of known exploits with script files to run the exploit yourself.
### ```msfconsole```
The kali/linux command to invoke a metasploit console.

Available scripts to run can be found using ```search <term>```

To use one of the exploits, enter ```use <path-to-exploit>```

### Exploiting a Target
After choosing an exploit to run, there are a few steps before executing the script.
1. First, use ```show options``` to see all the configurable aspects of the script.
2. Use ```set <option> <parameter>``` to configure the script appropriately.
    * For example, ```set RHOSTS <target IP(s)>``` is a common option to configure
3. After setting all the options necessary/desired, use ```check``` to determine if the target is exploitable. This step isn't always necessary but is a good practice to get into.
4. Given that the target can be exploited, using ```execute``` will run the script.

### Misc
* Running ```jobs``` will show exploits running in the background and typically aren't interactable. This depends on the exploit, however.
* Running ```sessions``` will show active exploits running. If a reverse shell is created on a target using this exploit, this will be stored in a session, for example.
* Payloads are different methods of which to deliver an exploit. Examples include reverse TCP and HTTP payloads, binding to ports, and simple bash connections. They can vary between Windows and Linux machines so be sure you are using the correct payload.
  * ```show payloads``` lists all available payloads for the current exploit.
  * ```set payload <payload>``` will use the payload specified against the target.
  * ```generate``` will produce your own payload and can be configured with a number of flags.
    * Use ```-h``` to view all the ways a payload can be configured.