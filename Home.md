Welcome to the Posit wiki!

I was just wondering where to put all my raves and ideas on Posit and associated stuff, and obviously, the Wiki is the place !

I only discovered Posits recently (end of July), and I found this a quite exciting idea, since the Arduino (8-bit AVR, not the various 32-bit architectures) is not particularly efficient when handling 4-byte floats. 

## Genesis of the interest 
In my original home project (not on GitHub), started in 2013, I used [panstamps](https://github.com/panStamp/arduino_avr) ([image](https://avatars.githubusercontent.com/u/7724123?s=200&v=4)) to manage a domestic floor heating system combining a heat pump and solar panels. One of the issues was the limited precision and variability of the ATmega328p ADC used for the temperature sensors (NI1000 resistors with long cables). Another issue was the hour-long delay between starting or stopping the floor heating and the impact on ambient temperature, which was additionally impacted by natural solar radiation through the windows. So I tried several [filtering](filtering) and extrapolation strategies using fixed-point arithmetic. I may make those into a public Arduino library on GitHub as well ... some day.
 
Today, I intend to move to [reinforcement learning strategies](https://michaeloneill.github.io/RL-tutorial.html), since the filtering and extrapolation never delivered an optimum strategy for comfort and consumption. On top of that, auto-consumption of photovoltaic-generated electricity will be required in a few years. Posit numbers may be a solution to avoid using too much memory.

## Some links of interest that I may or may not investigate
### on Posits
- [Comparing range and precision of IEEE and posit](https://www.johndcook.com/blog/2018/04/14/ieee-vs-posit/), John D. Cook's blog, 14/04/2018
- [Posits: the good, the bad and the ugly.](https://people.eecs.berkeley.edu/~demmel/ma221_Fall20/Dinechin_etal_2019.pdf), Florent de Dinechin et al., 2019
### on Reinforcement Learning
- [Recursive Least Squares for Linear Contextual Bandits](https://medium.com/expedia-group-tech/recursive-least-squares-for-linear-contextual-bandits-8ac7fd93b398), Parfenov, 2020
- [Multi-Step Reinforcement Learning: A Unifying Algorithm](https://arxiv.org/pdf/1703.01327), Asis et al., 2018
- [Contextual Multi-Armed Bandit Problems in Reinforcement Learning](https://hackernoon.com/contextual-multi-armed-bandit-problems-in-reinforcement-learning), Shkulov, 2023
- [GenRL easy implementations in Python : Tutorials](https://genrl.readthedocs.io/en/latest/usage/tutorials/index.html)
- [Bayesian Reinforcement Learning: A Survey](https://arxiv.org/pdf/1609.04436), Mohammad Ghavamzadeh et al., 2016
