**Incomplete:**

* MSP430 as I2C master AND SPI slave (for new Accelerometer/Magnetometer)
   * Must port SPI slave code to use UCA, and configure UCB for I2C

* Develop UI on Raspberry Pi to receive data from XBee and display

**In progress:**

* ILI9340 display library
   * Develop bitmaps and/or UI layout

* PCB Designs and Layouts
   * Need to get milling info from CoE

* Get MSP430s acting as SPI slaves
   * See [MSP430G2553 SPI Example](https://github.com/hp09d/SAE-Baja-Data-Acquisition/tree/master/MSP430G2553%20SPI%20Example)
   * Need to figure out how and where to load buffers so that new information is sent immediately

* Configure Hercules to communicate w/ XBee via the UART
   * See [SCI](https://github.com/hp09d/SAE-Baja-Data-Acquisition/tree/master/SCI) for up to date prototype

* SD card reading/writing on TMS570LS04x using mibSPI
   * Currently porting [FatFS](http://elm-chan.org/fsw/ff/00index_e.html) to use mibSPI

**Complete:**

* Configure Raspberry Pi to communicate with XBee
   * Works over both USB (via FTDI) and UART pins
   * See [PitUnit/UART_Example.c](https://github.com/hp09d/SAE-Baja-Data-Acquisition/blob/master/PitUnit/UART_Example.c) for an example using the UART pins