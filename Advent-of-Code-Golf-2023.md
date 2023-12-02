# Day 1: Trebuchet?!
Python, 218 bytes (Tim K.)
```py
import re
c=open("input.txt").read()
for s in"o1ne,t2wo,t3hree,f4our,f5ive,s6ix,s7even,e8ight,n9ine".split(","):c=c.replace(s[0]+s[2:],s).replace(s[1],2*s[1])
print(sum(int(a+b)for a,b in re.findall("\D?(\d).*(\d)\D",c)))
```