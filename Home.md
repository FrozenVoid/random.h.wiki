```
Random number generation provided:
rnd(val) returns a randomized val usually
used in a loop as seed
val_t x=100;for(int i=0;i<lim;i++){x=rnd(x);/*code for random x*/}

rnd1() is a generic random number generator
with fairly good quality. Used to provide
a deterministic stream of random data:
i.e. its initial value is static and can be 
compared with equivalent length of RNG data
produced by other program using rnd1();

rndbias() faster, lower quality generator which
isn't cryptographically strong(fails PractRand)
but sufficient for most uses(<2^32 numbers).

range(max) return number from 0 to max-1;
range32(max) same for uint32_t max limit(faster)
val_t x=range32(10);// x will be 0 to 9


```
