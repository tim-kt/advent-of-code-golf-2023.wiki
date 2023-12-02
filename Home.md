# Day 1: Trebuchet?!
## Part 2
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
# Day 2: Cube Conundrum
## Part 1
Python, 133 bytes (Tim K.)
```py
import re
print(sum((sum(ord(c)%3+12<int(i)for i,c in re.findall("(\d+) (.)",l))<1)*j for j,l in enumerate(open("i").readlines(),1)))
```
## Part 2
Python, 119 bytes (Tim K.)
```py
import re,math
print(sum(math.prod(max(map(int,re.findall("(\d+) "+c,l)))for c in"rgb")for l in open("i").readlines()))
```