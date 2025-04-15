# Programming Heatsink Fan Controller

The AXE5-Eagle board has a [MAX31760] Fan Controller used to sense a remote temperature sensing diode inside the Agilex-5 and control a 4-wire fan based on the temperature measured. The MAX31760 is highly programmable and provides many features. The AXE5-Eagle board is shipped with the MAX31760 having the default fan PWM duty cycle of 100% for all temperature measurements. In order to reduce the fan noise, the user may choose to configure the controller for other PWM settings. This reference design shows you how it can be done and saved in the controller's NVM.

## Design Project

The Quartus project uses a NIOS&reg;-V soft CPU along with a few peripherals, as seen in the figure below:

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/voltage_power_bd.png" width="300" hspace="40" />


<br>

[MAX31760]: <https://www.analog.com/en/products/max31760.html>