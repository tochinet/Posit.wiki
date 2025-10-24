## Some rants about the current limitations of the library

The purpose of this page is definitely not to duplicate the [software issues](https://github.com/tochinet/Posit/issues) here, but rather to illustrate some thoughts and (dis)illusions along my path to a successful library. Of course, your definition of successful may vary. At this moment, it doesn't look like many people are in dire need of Posits on Arduinos...

### Rounding towards zero may not be very appropriate
I may expand later, but it's probably obvious to you that 10 - 0.001 shouldn't be 9 (or 8). However, as stated in the design goals and non-goals, I don't intend to start bloating the code like suggested in [Posits: The good, the bad and the ugly](https://people.eecs.berkeley.edu/~demmel/ma221_Fall20/Dinechin_etal_2019.pdf). Handling G,R and S bits for all operations is too complex IMHO, but finding a nice compromise is however on the list of wishes. Maybe "rounding up when the next bit after lsb is one" fits the bill, as it is the first candidate that pops to mind. As always, opinions and comments are welcome.

### Looking for an efficient division algorithm
While the multiplication is a quite obvious operation (xor signs, add exponents, multiply mantissas, normalize), there are several division algorithms of different complexity and precision. 

### Lack of convergence for Sqrt
This issue will likely disappear, but I keeping here some of the ideas and thoughts that I went through while trying to solve the issue (preferably in some elegant way).

I added the Posit8 and Posit16 sqrt functions (along with next and prior) to the library for release 0.1.1, and I noticed that for some "mid-range" Posit8 numbers like 100, Newton-Raphson never converge. This may point to a real need to consider either a refined NR or a better rounding process : 
At first I tried to adopt a standard NR algorithm : first approximation of square root is number /2 (above 1) and *2 (below one), done by shifting up the internal value (VERY efficient !), and then refine by NR : approx = (approx + N/approx) /2

My first take was to do 2 iterations for Posit8 and 5 for Posit16. But since that may not be enough, I switched to a for loop including detection of equality between two successive approximations. And I discovered that Sqrt(Posit8(100)) never converges (it oscillates between 10 and 8). Quick and dirty fix is to set the maximum of NR passes to uneven, which delivers the right answer. But a better solution is required !

So I asked my friend [ChatGPT](https://chatgpt.com) and he didn't help a lot in itself, but allowed me to think of how I could make the solution smarter. The first approximation is not bad, and really simple, but the Newton-Raphson arithmetic is crazy, it uses Posit addition, multiplication and division (each time converting back and forth from Posit to split exponent and mantissa, and each time rounding. So I turned to [Wikipedia](https://en.wikipedia.org/wiki/Square_root), and I found that it also had a page with Newton Raphson, called here [Heron's method](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots#Heron's_method), and proposing **(.5 + mantissa/2) * 2<sup>n</sup>** as first approximation with a mantissa between 0.1<sub>BIN</sub> and 10<sub>BIN</sub> and an even exponent (2<sup>2n</sup>). Now **that** looks better.

Since Newton Raphson should double the number of correct digits at each iteration, and Posit8 is in dire need of more precision, I also decided to first implement the algorithm for Posit16, and to use casting for Posit8.

### New algorithm for Posit16 square root

Three weeks later, the algorithm is in the library and working with good precision for several numbers, using separate calculations for exponent and mantissa : as shown above, finding the exponent is trivial : **exponent(root) = exponent(square) / 2**. Calculations for the mantissa are much more tricky : we need to find a good first approximation, and then iterate Newton-Raphson.
- A first approximation is given by **mantissa<sub>root</sub> / 2** for even exponents of the square. If the exponent is uneven, we add 0x8000 to the (unsigned) root mantissa approximation.
- The formula for NR is **root<sub>n+1</sub> = (root<sub>n</sub> + square / root<sub>n</sub>) /2**. This makes sense since both terms are approximations of the root. However, the [fixed point](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) nature of the mantissa gets in the way, as **mantissa<sub>square</sub> / mantissa<sub>root</sub> = 0**, and the sum of the two terms (with leading one) overflows the uint16_t. 

So my crazy idea then was to consider mantissas without leading one (like coded in the Posit) and shift the numbers to the right. In addition, I derived a modified version of the NR equation based on a substitution of (1+mantissa) :

> **1 + mantissa<sub>n+1</sub> = (1 + mantissa<sub>n</sub> + ((1 + mantissa<sub>square</sub>) / (1 + mantissa<sub>n</sub>))) /2** 
>
> **1 + mantissa<sub>n+1</sub> = ((1 + mantissa<sub>n</sub>)<sup>2</sup> + (1 + mantissa<sub>square</sub>) / (1 + mantissa<sub>n</sub>)) /2**
>
> **1 + mantissa<sub>n+1</sub> = (1 + 2 * mantissa<sub>n</sub> + mantissa<sub>n</sub><sup>2</sup> + 1 + mantissa<sub>square</sub>) / (1 + mantissa<sub>n</sub>) /2**
>
> **1 + mantissa<sub>n+1</sub> = (2 + 2 * mantissa<sub>n</sub> + mantissa<sub>n</sub><sup>2</sup> + mantissa<sub>square</sub>) / (2 + 2 * mantissa<sub>n</sub>)**
>
> **1 + mantissa<sub>n+1</sub> = 1 + (mantissa<sub>n</sub> * (1 + mantissa<sub>n</sub>) + mantissa<sub>square</sub> - mantissa<sub>n</sub>) / (1 + mantissa<sub>n</sub>) /2**
>
> **mantissa<sub>n+1</sub> = (mantissa<sub>n</sub> * (1 + mantissa<sub>n</sub>) + mantissa<sub>square</sub> - mantissa<sub>n</sub>) / (1 + mantissa<sub>n</sub>) /2**
>
> **mantissa<sub>n+1</sub> = (mantissa<sub>n</sub> + (mantissa<sub>square</sub> - mantissa<sub>n</sub>) / (1 + mantissa<sub>n</sub>)) /2**

Finally, I added a special "fractional division" routine that calculates 0.zzz = 0.xxx/0.yyy (with x<y).

## Ideas for trigonometric functions

I also added sin, cos, tan and atan to the library, using [Taylor series](https://en.wikipedia.org/wiki/Taylor_series#Trigonometric_functions). For "small numbers", **sin x = x - x^3/6** is a reasonable approximation. At the moment however nothing prevents you to ask for sin(50), which makes no sense in terms of precision. Presumably the algorithm itself should be limited, for example to maximum 45° (PI/4), then be switched  with **y = PI/2 - x ; sin x = cos y = 1 - y^2/2** between 45° and 90° or another similar approach. 

While  are commonly used, better solutions may be found using [Chebyshev polynomials](https://en.wikipedia.org/wiki/Chebyshev_polynomials) as discussed in the famous [Computer Approximations](https://www.amazon.com/John-F-Hart/dp/0882756427) book of 1968 or 1978. Unfortunately, that book seems very very difficult to find. Another thought is that Posit numbers without exponent field (like Posit<8,0>) are actually linear between -1 and +1. This could be used to simplify the calculations. 

Another potential approach is to use [[CORDIC]] algorithms. But it seems more targeted for microcontrollers without HW multiplier.

To be continued...

