# Block Diagram

![image](https://user-images.githubusercontent.com/69910514/92589881-e221ed80-f2b8-11ea-8e0c-f805f7dabe20.png)

# Theoretical Background

* I2C communication is the short form for inter-integrated circuits.<br>
*I2C protocol is a simple two wire line protocol which is used to transfer data from one device to another device. I2C Bus (Interface wires) consists of just two wires and are named as Serial Clock Line (SCL) and Serial Data Line (SDA).<br>
*I2C is simple, bidirectional, half Duplex protocol.<br> 
*This Serial Communication Protocol is developed by Philips Semiconductor (NXP Semiconductors).<br>
*This is a type of synchronous serial communication protocol. It means that data bits are transferred one by one at regular intervals of time set by a reference clock line.<br> 

## Master and Slave Devices

The devices connected to the I2C bus are categorized as either masters or slaves. Each  slave device has a 7-bit address that needs to be unique on the bus.  When a master device wants to transfer data to or from a slave device, it specifies this particular slave device address on the SDA line and then proceeds with the transfer. So effectively communication takes place between the master device and a particular slave device.

 ![image](https://user-images.githubusercontent.com/69910514/92590094-3f1da380-f2b9-11ea-8729-d2e5e706f40a.png)

*In normal state both lines (SCL and SDA) are high.<br>
*The communication is initiated by the master device.<br>
*It generates the Start condition followed by the address of the slave device.<br>
*If the bit 0 of the address byte was set to 0 the master device will write to the slave device. Otherwise, the next byte will be read from the slave device.<br>  
*All the slave devices on the I2C bus compare these address bits with their address.<br>
*Once all bytes are read or written the master device generates Stop condition .<br>
*This signals to other devices on the bus that the communication has ended and another device may use the bus.<br>

![image](https://user-images.githubusercontent.com/69910514/92590162-5f4d6280-f2b9-11ea-9b5c-7a260847ddd3.png)
