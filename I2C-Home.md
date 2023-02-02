Welcome to the i2c wiki!  
[specification by PHILIPS](https://www.pololu.com/file/0J435/UM10204.pdf)  
  
## Buses
* **Only two buses SDA and SCL each of one bit capacity means only one bit can be transferred at a time.**
* **initially they are pulled up means HIGH by default.**
* **To start a transaction open drain should drive low means SDA should go '0'**
* **As we can send only one bit at a time it consumes many clock cycles for a transfer based on data bits and address bits ,acknowledgement bits  and start and stop bits. start 1 bit,address 7 or 10 (fix only one),ack 1 bit,data 8 bits,ack 1 bit,stop 1 bit.**
* **In address MSB is sent first.**
* **For continuous transfer the address remains same but data is sent back to back alongwith ack bits.**
* **To start the sda line goes high to low and scl is high**
* **To stop the sda line goes low to high. and scl is high**  
* **Tri state buffers are used to avoid traffic and conflicts between multiple masters like sda_o is the input to tristate with sda_en as enable and sda_o as output.**  
* **In I2C when sda_o is HIGH sda_en is 0 as the bus will be always high no need of mentioning again but when sda_o is LOW then sda_en is HIGH and drives the SDA line LOW and as I2C is ZERO dominant protocol.** 