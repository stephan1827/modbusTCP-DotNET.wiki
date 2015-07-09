# Introduction
![](https://drive.google.com/file/d/0Bz7f34GpL1nqSVJtcTNTaHpNVjQ/view?usp=sharing)
This article explains a Modbus TCP common driver class. This class implements a Modbus TCP master driver.

## It supports the following commands:

* Read coils
* Read discrete inputs
* Write single coil
* Write multiple coils
* Read holding register
* Read input register
* Write single register
* Write multiple registers

Background
I will not explain how the Modbus protocol works in detail because there is plenty of information available online.

[Modbus IDA home page](http://www.modbus.org/)
[Modbus IDA PDF documentation](http://www.modbus.org/docs/Modbus_Messaging_Implementation_Guide_V1_0a.pdf)

## Using the code
All commands are sent in synchronous or asynchronous mode. If a value is accessed in synchronous mode, the program will stop and wait for the slave to respond. If the slave does not answer within a specified time, a timeout exception is called. The class uses multi-threading for both synchronous and asynchronous access. The class opens two communication channels for each slave. This is necessary because the synchronous thread has to wait for a command to finish. This would block the asynchronous connection. The class directory contains a help file (ModbusClassTCP\doc) with detailed information for every function.

A sample application is included in the package that shows the basic features. It uses asynchronous mode for all function calls. The sample has some additional code to make the result handling more comfortable.

## Points of Interest
Remember that a lot of Modbus clients use a watchdog telegram to make sure the master is still active. If you don’t call this watchdog within a specified time, the slave will close the connection. This feature is used to avoid unused open ports when the connection is interrupted.

## History
Version 3.3 (6/14/2013)

- Fixed: ID high and low byte swapped
- Added: Modbus parameter UNIT added to function calls

Version 3.2

First release