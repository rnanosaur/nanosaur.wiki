To check if all I2C devices are connected, you can run from the NVIDIA Jetson shell this command:

The main reference is on [Nanosaur exp board](https://github.com/rnanosaur/nanosaur-exp-board)

All devices are:
* **BUS 0**
  * **0x3C** - right display
* **BUS 1**
  * **0x3C** - left display  
  * **0x60** - motor driver

```
sudo i2cdetect -y -r [BUS]
```
Where **[BUS]** is the bus if you want to read.

# Reinstall I2C services

```
sudo apt-get install -y python-smbus
sudo apt-get install -y i2c-tools
```