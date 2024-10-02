Welcome to the Posit wiki!

I was just wondering where to put all my raves and ideas on Posit and associated stuff, and obviously, the Wiki is the place !

I only discovered Posits recently (end of July), and I found this a quite exciting idea, since the Arduino (8-bit AVR, not the various 32-bit architectures) is not particularly efficient when handling 4-bytes floats. 

## Genesis of the interest
In my old home original project (not on GitHub), I used [panstamps](https://github.com/panStamp/arduino_avr) to manage a domestic heating system combining a heat pump and solar panels. One of the issues was the ADC precision and variability of the ATmega328p for the temperature sensors. Another was the hour-long delay between the heating phase and the ambient temperature. So I tried several [filtering](filtering) and extrapolation strategies using fixed point arithmetic.

Now, several years later, I want to move to reinforcement learning strategies, since the filtering and extrapolation never delivered an optimum strategy for comfort and consumption. Posit numbers may be a key to avoid using too much memory.