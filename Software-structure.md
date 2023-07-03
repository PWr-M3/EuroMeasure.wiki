# EuroMeasure

## System architecture
EuroMeasure system consists of at least one Master device and N slave devices. Master device communicates with slave devices using I2C bus via proprietary protocol

***

### EuroMeasure I2C Protocol
The protocol assumes a master-multislave communication. Each transaction starts with a query issued by the master. It consists of an I2C address of the slave device, as a standard part of I2C communication. The rest, send as raw data is:
1. **Command index** 
<1 byte>Command to be issued. Some commands apply to all devices
2. **Argument**
<n bytes>Used to contain an argument. Now it is the start of the data frame
3. **Checksum** 
<1 byte> XOR of every byte of the query