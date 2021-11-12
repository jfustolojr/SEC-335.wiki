# SUID
```find /directory -perm /4000 2>/dev/null```

* ```-perm /4000``` is what specifically looks for SUID files.

* ```2>/dev/null``` removes errors or permission denied returns.
# World Writable
```find /directory -type f -perm -o+w 2>/dev/null```

* ```-type f``` specifies the type of object you're looking for. Other useful entries are ```d``` for directory or ```l``` for symbolic link

* ```-perm -o+w``` looks for world writeable files.

* ```2>/dev/null``` again removes errors.

***

You may need to include ```-maxdepth``` for either command depending on the directory you're searching and the number of SUID or World Writeable files there are.