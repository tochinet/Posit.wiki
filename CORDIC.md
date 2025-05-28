My fireside conversations with GhatGPT on the best way to calculate sin and cos with posits introduced me with [CORDIC](https://en.wikipedia.org/wiki/CORDIC) algorithms. Interesting, especially because they are not limited to calculations of sin and cos, but can be generalized to calculate [other functions](https://en.wikibooks.org/w/index.php?title=Digital_Circuits/CORDIC&section=14#Directly_computable_functions).

Very interesting but not pursued as :
- it is most interesting when you don't have a HW multiplier (and the ATmega328p has one)
- it is iterative, with one bit precision per iteration. Nice, but very slow.