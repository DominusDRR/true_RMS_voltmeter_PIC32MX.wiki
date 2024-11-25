I'm going to do the project with XC32, with MPLAB Harmony 3 and with MCC.

I'm leaving the steps in images if someone, at some point, wants to create a project with the mentioned tools.

First, in MPLAB X I start a new project with H3 with MCC:

![Create a project](https://pbs.twimg.com/media/FxpLeMXXgAIhkbE?format=png&name=900x900)

Then I select another window that opens, where I must select the path where the H3 repository was downloaded.

![](https://pbs.twimg.com/media/FxpL3MfWcAEKvbK?format=png&name=900x900)

Next, I indicate where I want to create my project:

![](https://pbs.twimg.com/media/FxpMNfgWwAAACE7?format=png&name=900x900)

Finally, I select the microcontroller I want to use.

![](https://pbs.twimg.com/media/FxpNpM4XoAImuoE?format=png&name=900x900)

Then the content manager wizard opens, where I select the option for H3.

![](https://pbs.twimg.com/media/FxpP5ScX0AAbbxJ?format=png&name=large)

![](https://pbs.twimg.com/media/FxpQDfjXgAIVgdv?format=png&name=large)

Finally the MCC looks like this:

![](https://pbs.twimg.com/media/FxpTFqIXsAAI8U4?format=png&name=large)

With the System module, you can calibrate the configuration bits, also known as fuses.

![](https://pbs.twimg.com/media/FxpTc6EX0AALQcZ?format=png&name=900x900)

The first configuration word is called DEVCFG3 and has three parts.

USERID allows us to add an identification number that could be the firmware version or any other information.

A feature of this MCU family is that the outputs or inputs of various peripherals can be ‘placed’ on different terminals of the MCU. This is an advantage over other microcontrollers because very often several peripherals share the same terminals. For example, if the RS232 asynchronous serial communication module is used, the SPI module could no longer be used and vice versa.

With this microcontroller family, this problem is easily solved by assigning the inputs and outputs of the other peripheral to other terminals.

The peripherals that do not have this advantage are the I2C communication module and the ADC converter, whose terminals are fixed.

Setting PMDL1WAY to ON allows us to block the Peripheral Module once, which allows us to disable a peripheral module once, until the MCU's external terminals are correctly assigned. After all the peripherals have been correctly configured, there is no way to modify the PPS again until the MCU is restarted.

Setting IOL1WAY to ON allows us to block the RPnR registers once for the correct assignment of the terminals to the peripheral.

![DEVCFG3](https://pbs.twimg.com/media/FxpU6S5XgAAt3Hz?format=png&name=small)





