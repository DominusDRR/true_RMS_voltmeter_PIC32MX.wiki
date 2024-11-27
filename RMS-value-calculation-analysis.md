To calculate the RMS I must meet the following condition of several samples acquired by the ADC according to the following equation:

![](https://docs.openenergymonitor.org/_images/equation3.png)

The maximum value measured by the ADC would correspond to 300V, while the minimum is -300V (Obviously this signal must be conditioned to the maximum and minimum values ​​of the ADC)

Before applying the equation above, I think I should change the values ​​obtained from the ADC to voltage levels.

The ADC has 4 options for the conversion result

![](https://pbs.twimg.com/media/FxvmEwzWcAAPHNb?format=png&name=medium)

**Each of the values ​​must be multiplied by a slope or gain m and added to a shift or constant c, to arrive at the minimum and maximum voltage values.**

 V(t) = (ADC value(t))* m + c

For the first option it would be:

1023*m + c = 300
0*m + c = -300

From here m = 200/341 and c = -300.

For the second option it would be:

511*m + c = 300
-512*m + c = -300, where m = 200/341 and c = 0.293

For the third option it would be:

0.999*m + c = 300
0*m + c = -300 , where m = 600.6006 and c =-300

And the last one would be:

0.499*m + c = 300
-0.5*m + c = -300, where m = 109.111 and c = 245.

**With these results I think that the first option seems to be the best.** (32 bits Integer format)

That is to say, each value obtained from the ADC must be multiplied by m and added to c. The result must be squared and each of these values ​​must be added.

The total sum must be divided by the number of samples obtained in the time period, and this new result must be taken as the square root.

Now, it seems to me that this constant m could be taken out of the summation, and the constant c would be another separate summation, that is to say, I think that before multiplying each value by m and adding c, the summation could be performed without altering the acquired values ​​yet, and then, with the final result, I would multiply by a gain and add it.

In this way, I could relieve the calculation load on the microcontroller's CPU.

So the equation to calculate the RMS value would be like this:

![](https://pbs.twimg.com/media/GdZV88AXAAADDXd?format=png&name=small)
