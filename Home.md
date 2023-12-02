# Day 1: Trebuchet?!
Python, 221 bytes (Tim K.)
```py
import re
c=open("input.txt").read()
for s in"o1ne,t2wo,t3hree,f4our,f5ive,s6ix,s7even,e8ight,n9ine".split(","):c=c.replace(s[0]+s[2:],s).replace(s[1],2*s[1])
print(sum(int(a+b)for a,b in re.findall("\D?(\d).*(\d)\D",c)))
```

Perl, 202 bytes (Noah M.)
```perl
perl -lne '@w=qw(one two three four five six seven eight nine);@h{@w}=1..9;@n=/(?=($w[0]|$w[1]|$w[2]|$w[3]|$w[4]|$w[5]|$w[6]|$w[7]|$w[8]|\d))/g;$_=$h{$_}||$_ for @n;$s+=@n[0].$n[-1]}{print $s' input.txt
```