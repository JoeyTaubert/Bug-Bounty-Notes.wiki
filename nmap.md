# nmap

The Legal Stuff: [nmap.org](https://nmap.org/book/legal-issues.html)

## Basic nmap Scan (for CTF)
<code>nmap -A -p- -Pn (IP_ADDRESS) -v</code>

## Basic nmap Scan (for bug bounty)
<code>nmap -A -F -T1 (IP_ADDRESS) -v</code>
<br>💡-F scans top 1000 ports, -T1 is the slowest speed of nmap, where -T5 would be the fastest