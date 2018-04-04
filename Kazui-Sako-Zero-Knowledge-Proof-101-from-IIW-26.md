# Zero Knowledge Proof 101

Given by Kazui Sako
----------

Simple one way function explanation:

x -> f(x)

Easy to go one way to f but mathematically hard to go from f(x) to x.

The most common example is a hash function.

Known(public): g, p:prime

g is a constant
p has to be prime

f(x) = g ^ x mod p

Easy to know x and compute g ^ x mod p

=====================

Use case of a hash function:

register password(x)

It is not smart to store password(x) in plaintext, so we register password as f(x)

From there it is easy to compute that x = f(x)

=====================

Zero knowledge proof (ZKP)
-------

I want to prove I know x without giving any information about x.

So again:

Known(public): g, p:prime
g is a constant
p has to be prime

random number 'r'

Send Bob 'u = g^r mod p'

Bob receives u

Bob returns a challenge. Either 0 or 1 

e = 0 || 1

If Alice receives 0, v = r 
Else if Alice receives 1 Alice returns r + x

e = 0 -> v = r 
e = 1 -> v = r + x

Bob says if e = 0 -> g^v = u (mod p?)
if Bob sends e = 1 -> g^v = u*f(X) (mod p?)


(I think this is more accurate)

Bob says if e = 0 -> g^v mod p = u
Bob says if e = 1 -> g^v mod p = u*f(x)

=====================

Cheat with:

u = g ^ r mod p / f(x)

Multi-rounds of this where 'r' is different every time.

```
g = number

p = prime

t = number of rounds/iterations

for t:
    r = random number

    Send Bob 'u = g^r mod p'
    Bob receives u
    Bob returns 0 or 1 as 'e'

    If Alice receives e==0:
        v = r
        return v to Bob
        g^v mod p = u

    If Alice receives e==1:
        v = r + x
        return v
        g^v mod p = u*f(x)
```
====================

1) (Correct) Alice is always accepted (pass)

2) Chris(bad actor) with high probability, will be rejected.

3) By performing this protocol, information on x is not revealed.

====================

If Alice performs correctly she will send.

v = r when e = 0

v = r + x when e = 1

Otherwise, the bad actor (Chris) will most likely send "garbage"

====================

More secure method of ZKP:

if e < 2 ^ 160

Alice:

v = r + x * e

Bob:

g^v mod p = u*f(x)^e

=====================

If you want this to be non interactive:

e = H(u) where H is hash

in this case:

g^v mod p = u*f(x)^H(u) 

Both Alice and Bob run H(u) individually and do not pass it.

======================

Paper recommendation given by Alan Karp:

Comparing information without sharing