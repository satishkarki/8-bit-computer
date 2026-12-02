## 1. RAM Design

Let's start with 1 bit. If we go back to [Part-3-Register.md](Part-3-Register.md) - section 2 Desigining 1 bit register, her is the familiar circuit of 1 bit register

![1 bit register](Image-assets/Part-3-Register/1-bit-register.png)

Now, lets expand on this. Let's say we settle on 4bit memory address, this allows us to access 2^4 =16 addresses and we want each address to be 8 bits(1 byte), that means we need 138 of 1 bit registers.

This is how our 16 words *1 byte memory will look like:
![16*8 memory](Image-assets/Part-5-RAM/memory_16x8_wiring.png)

Now the question is - how to access each particular address out of these 16 addresses? The answer is address decoder that takes 4 bit selector input and gives us 16 output. Let's design this  first in `Digital`.

![4-bit-address-encoder](Image-assets/Part-5-RAM/4-bit-address-encoder.png)

`Digital` aleady has an inbuilt decoder which is represented in the right side of the above screenshot. 


With all the above context, let's look at the block diaram of [74F189 IC](https://eater.net/datasheets/74189.pdf), which should make sense now. This is the IC we will be using in our RAM build. 

![Block-Diagram-74F189](Image-assets/Part-5-RAM/Block-Diagram-74F189.png)

## 2. RAM Build

[74F189 IC](https://eater.net/datasheets/74189.pdf) is a  64-bit (16-WORD * 4-BIT) memory cell array. For our RAM we will need two of these. Along with 74F189, we are using two 7404 Hex inverting gates and one 74245 Octal bus transceiver to connect to our data bus.

Here is how the circuit looks like:
![16-Words-x-8-Bits-RAM](Image-assets/Part-5-RAM/16-Words-x-8-Bits-RAM.png)

RAM memory address 0xO (A4 A3 A2 A1 : 0000) is storing 0x81 (D8 D7 D6 D5 D4 D3 D2 D1 : 10000001) as shown in the screenshot.






