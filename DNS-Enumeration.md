## Code used in Class Activity 3.1
* My [DNS Resolver](https://github.com/jfustolojr/SEC-335/blob/main/week3/dns-resolver.sh) accepts a network prefix and a server name and returns a list DNS Resolutions for each IP open on the provided network.
* My [Port Scanner](https://github.com/jfustolojr/SEC-335/blob/main/week3/portscanner2.sh) takes advantage of TCP connections to determine if a provided port is open in a range of provided IPs.
## New commands:
* ```grep -E``` While we've used grep before, the -E allows for an extended list of regular expression characters to be used, such as:
  * ```+``` searches for the character before the plus one or more times in a string
  * ```?``` searches for the preceding character zero or one times in a string
  * ```{n,m}``` searches for the preceding character n-m times in a string. n or m can be removed to remove the minimum or maximum cap.
* ```awk``` an inline text editor. We used it to format our zone transfer output file with ```print $1","$5``` to only grab the first and fifth column of data.
* ```cut``` a great formatting tool. Paired along with:
  * ```-d``` to specify a delimiter to make "cuts" between
  * ```-f``` to specify which number "cut" to return.
    * For example, ```cut -d " " -f 4``` will take a string, separate the words (or other data) by spaces, and return the 4th word (or data point) in the string.
