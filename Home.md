# Day 1: Trebuchet?!
## Part 2
Python, 210 bytes (Tim K.)
```py
import re
c=open("i").read()
for s in"o1ne t2wo t3hree f4our f5ive s6ix s7even e8ight n9ine".split():c=c.replace(s[0]+s[2:],s).replace(s[1],2*s[1])
print(sum(int(a+b)for a,b in re.findall("\D?(\d).*(\d)\D",c)))
```

Perl, 202 bytes (Noah M.)
```perl
perl -lne '@w=qw(one two three four five six seven eight nine);@h{@w}=1..9;@n=/(?=($w[0]|$w[1]|$w[2]|$w[3]|$w[4]|$w[5]|$w[6]|$w[7]|$w[8]|\d))/g;$_=$h{$_}||$_ for @n;$s+=@n[0].$n[-1]}{print $s' input.txt
```
# Day 2: Cube Conundrum
## Part 1
Python, 121 bytes (Tim K.)
```py
import re
print(sum((sum(ord(c)%3+12<int(i)for i,c in re.findall("(\d+) (.)",l))<1)*j for j,l in enumerate(open("i"),1)))
```
## Part 2
Python, 107 bytes (Tim K.)
```py
import re,math
print(sum(math.prod(max(map(int,re.findall("(\d+) "+c,l)))for c in"rgb")for l in open("i")))
```

# Day 3: Gear Ratios
## Part 1
Python, 278 bytes (Tim K.)
```py
import re
f=open("i").read().split()
l=len(f[0])
f="".join(f)
t=0
for m in re.finditer("\d+",f):i,j=divmod(m.start(),l);k=m.end()%l or l;a=max(j-1,0);b=min(k,l-1);r=i*l;p=r-l;q=r+l;c=f[p+a:p+b+1]*(i>0)+f[q+a:q+b+1]+f[r+a]*(j>0)+f[r+b]*(k<l);t+=int(m[0])*(c!=len(c)*".")
print(t)
```

# Day 4: Scratchcards
## Part 1
Python, 125 bytes (Tim K.)
```py
print(sum(int(2**(len((s:=[set(map(int,x.split()))for x in l.split(":")[1].split("|")],s[0]&s[1])[1])-1))for l in open("i")))
```

## Part 2
Python, 203 bytes (Tim K.)
```py
p=[len((s:=[set(map(int,x.split()))for x in l.split(":")[1].split("|")],s[0]&s[1])[1])+1 for l in open("i")]
l=len(p)
m=[1]*l
for i in range(l):m[i+1:i+p[i]]=[x+m[i] for x in m[i+1:i+p[i]]]
print(sum(m))
```

# Day 5: If You Give A Seed A Fertilizer
## Part 1
Python, 130 bytes (Tim K.)
```py
import math,re
print(math.prod(sum(i*(t-i)>d for i in range(t))for t,d in zip(*[map(int,re.findall("\d+",l))for l in open("i")])))
```

## Part 2
Python, 91 bytes (Tim K.)
```py
t,d=[int("".join(x.split()[1:]))for x in open("i")]
print(sum(i*(t-i)>d for i in range(t)))
```
# Day 7: Camel Cards
## Part 1
Python, 265 bytes (Tim K.)
```py
g=lambda x:(n:=sorted([x.split()[0].count(c)for c in"AKQJT98765432"]),10*n[-1]+n[-2])[1]
print(sum(i*int(l.split()[1])for i,l in enumerate(sorted(sorted(open("i"),key=lambda x:int(x.split()[0].translate(dict(zip(map(ord,"AKQJT"),map(ord,"EDCBA")))),16)),key=g),1)))
```
## Part 2
Python, 299 bytes (Tim K.)
```py
s="AKQT98765432"
g=lambda x:max((n:=sorted([x.replace("J",c).split()[0].count(d)for d in s]),10*n[-1]+n[-2])[1]for c in s)
print(sum(i*int(l.split()[1])for i,l in enumerate(sorted(sorted(open("i"),key=lambda x:int(x.split()[0].translate(dict(zip(map(ord,"AKQTJ"),map(ord,"DCBA1")))),16)),key=g),1)))
```
# Day 9: Mirage Maintenance
## Part 1
Python, 128 bytes (Tim K.)
```py
t=0
f=[list(map(int,l.split()))for l in open("i")]
for s in f:t+=s[-1];f+=[[b-a for a,b in zip(s,s[1:])]]*(set(s)!={0})
print(t)
```
## Part 2
Python, 128 bytes (Tim K.)
```py
t=0
f=[list(map(int,l.split()))for l in open("i")]
for s in f:t+=s[0];f+=[[a-b for a,b in zip(s,s[1:])]]*(set(s)!={0})
print(t)
```