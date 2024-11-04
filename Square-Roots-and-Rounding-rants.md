## Some rants about the current limitations of the library

Could this wiki page gradually minimise itself ? That would be nice.
The purpose is definitely not to duplicate the issues here, but rather to illustrate some thoughts and disillusions along my path to a successsful library. Of course, your definition of successful may vary.

### Rounding towards zero is not appropriate

I may expand later, but it's probably obvious to you that 10 - 0.001 shouldn't be 9 (or 8). But as stated in the design goals and non-goals, I don't intend to start bloating the code like suggested in [Posits: The good, the bad and the ugly](https://people.eecs.berkeley.edu/~demmel/ma221_Fall20/Dinechin_etal_2019.pdf). Even handling G,R and S bits for all operations is too complex. Finding a nice compromise is however on the list of wishes. Simply "rounding up when the next bit after lsb is one" is the first candidate that pops to mind. 

### Lack of convergence for Sqrt
Well here we are, this is also an issue. But while the issue will likely disappear, maybe it is worth keeping here some of the ideas that I went through while trying to solve the issue (preferably in some elegant way).

I added the Posit8 and Posit16 sqrt functions (along with next and prior) to the library, and I realised that for some "mid-range" numbers, Newton-Raphson doesn't converge. This may point to a real need to consider either a refined NR or a better rounding process : 
At first I tried to adopt a standard NR algorithm : approximation of square root is number /2 (above 1) and *2 (below one), done by shifting up the internal value (VERY efficient !), and then refine by NR : approx = (approx + N/approx) /2

My first take was to do 2 iterations for Posit8 and 5 for Posit16. But I realised it may not be enough, so I migrated to a for loop including detection of equality between two successive approximations. And guess what ? Sqrt(Posit8(100)) does not converge (it oscillates between 10 and 8). Quick and dirty fix is to set max NR passes to uneven, which delivers the right answer. But a better solution is required !

So I asked my friend [ChatGPT](https://chatgpt.com) and he didn't help a lot in itself, but allowed me to think of how I could make the solution smarter. The first approximation is not bad, and really simple, but the Newton-Raphson arithmetic is crazy, it uses Posit addition, multiplication and division (each time converting back and forth from Posit to split exponent and mantissa, and each time rounding. So I turned to [Wikipedia](https://en.wikipedia.org/wiki/Square_root), and I found that it also had a page with Newton Raphson, called here [Heron's method](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots#Heron's_method), and proposing **(.5 + mantissa/2) * 2<sup>n</sup>** as first approximation with a mantissa between 0.1 and 10 and an even exponent (2<sup>2n</sup>). Now **that** looks better.

Since Newton Raphson should double the number of correct digits at each iteration, and Posit8 is in dire need of more precision, I also decided to first implement the algorithm for Posit16, and then I'll cast for Posit8.