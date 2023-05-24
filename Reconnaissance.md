

# nmap

The Legal Stuff: [nmap.org](https://nmap.org/book/legal-issues.html)

## Basic nmap Scan (for CTF)
<code>nmap -A -p- -Pn (IP_ADDRESS) -v</code>

## Basic nmap Scan (for bug bounty)
<code>nmap -A -F -T1 (IP_ADDRESS) -v</code>
<br>💡-F scans top 1000 ports, -T1 is the slowest speed of nmap, where -T5 would be the fastest


# ffuf
dirb is available too, but ffuf has better options. These are [web fuzzers](https://www.google.com/search?q=what+is+a+web+fuzzre&rlz=1C1CHBF_enUS1003US1003&sxsrf=APwXEdfZMEX_9TtypbVMsU_eRoSpAFlR7w%3A1684953590927&ei=9lluZNiPOIvn5NoPxoyMmAE&ved=0ahUKEwjY4v-hzY7_AhWLM1kFHUYGAxMQ4dUDCBA&uact=5&oq=what+is+a+web+fuzzre&gs_lcp=Cgxnd3Mtd2l6LXNlcnAQAzIHCAAQDRCABDIICAAQigUQhgMyCAgAEIoFEIYDMggIABCKBRCGAzoKCAAQRxDWBBCwAzoECCMQJzoHCCMQigUQJzoHCAAQigUQQzoICAAQigUQkQI6DQgAEIoFELEDEIMBEEM6CwguEIAEELEDEIMBOgsIABCKBRCxAxCDAToLCAAQgAQQsQMQgwE6BQgAEIAEOggILhCABBCxAzoICC4QsQMQgAQ6CAgAEIAEELEDOgYIABAWEB46CAgAEBYQHhAPSgQIQRgAUNIHWK8YYLsZaANwAXgAgAF1iAHyDZIBBDE0LjWYAQCgAQHIAQjAAQE&sclient=gws-wiz-serp) that are used to inject data into a program/stack to detect bugs. 
<br>![image](https://github.com/JoeyTaubert/Bug-Bounty-Notes/assets/71150744/59a8de40-8df4-4507-a2e5-8f29bcbf8f85)
<br>💡 Where <code>-p</code> specifies the delay
