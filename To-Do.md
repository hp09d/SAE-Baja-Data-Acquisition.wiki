**Not in progress:**
---------------------

**In progress:**
---------------------
* Fix power reg issues

* PCB Designs and Layouts
   * Need to finish board designs
      * Waiting on power system issues to complete power reg board

* Develop UI on Raspberry Pi to receive data from XBee and display
   * Qt prototype working
   * Send and receives data from UART, displays data

* Get MSP430s acting as SPI slaves
   * Need to figure out how and where to load buffers so that new information is sent immediately
   * Get multibyte transfers working

* MSP430 as I2C master AND SPI slave (for new Accelerometer/Magnetometer)
   * Bit banging I2C works
   * Needs completed SPI slave code

* Hall Effect Sensor Module
   * Needs working multibyte SPI
   * Need to quantify performance, bandwidth, etc

**Complete:**
-----------------

* Configure Raspberry Pi to communicate with XBee
   * Works over both USB (via FTDI) and UART pins

* SD card reading/writing on TMS570LS04x using mibSPI

* Configure Hercules to communicate w/ XBee via the UART
   * Two way comms working

* ILI9340 display library for Hercules