## Limitations of current library

Could this wiki page gradually minimise itself ? That would be nice

### Rounding towards zero is not appropriate

I may expand later, but it's probably obvious to you that 10 - 0.001 shouldn't be 9 (or 8)

### Lack of convergence for Sqrt
I added the Posit8 and Posit16 sqrt functions (along with next and prior) to the library, and I realised that for some "mid-range" numbers, Newton-Raphson doesn't converge. This may point to a real need to consider either a refined NR or a better rounding process : 
At first I tried to adopt a standard NR algorithm : approximation of square root is number /2 (above 1) and *2 (below one), done by shifting up the internal value (VERY efficient !), and then refine by NR : approx = (approx + N/approx) /2

My first take was to do 2 iterations for Posit8 and 5 for Posit16. But I realised it may not be enough, so I migrated to a for loop including detection of equality between two successive approximations. And guess what ? Sqrt(Posit8(100)) does not converge (it oscillates between 10 and 8). Quick and dirty fix is to set max NR passes to uneven, which delivers the right answer. But a better solution is required !