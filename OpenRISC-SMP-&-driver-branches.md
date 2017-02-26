I have been tracking the out of stream patches with this google spreadsheet. 

* [OpenRISC patches sheet](https://docs.google.com/spreadsheets/d/1McpjtojGBNGnFFOLAn28fAQLJooj1rhq1co0YcRkoGI/edit?usp=sharing) - Details on which patches have been squashed and picked

The patches are each split into a separate branch.

* The branches are all in my github here
* If none of these go into 4.12 we will move to 4.13, they can be rebased at that time with `git rebase -i v4.12-rcX`
* Listed below in order of my priority please let me know if something is more important that the other
* If there is no todo list I haven't looked at it yet, or didn't have time to update this wiki

## SMP Support

* Branch - [openrisc-4.12-smp](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-smp)

SMP support for the openrisc architecture

### TODO

* The `spinlocks` implementation should change to qrwlocks and qspinlocks (suggested by peter z)
* The `ompic` driver needs review by drivers team (gregkh)
* Testing
* Fix hack in `time: make timers work with smp`

## Driver - gpio jbtrivial
* Branch - [openrisc-4.12-gpio-jbtrivial](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-gpio-jbtrivial)

GPIO driver

### TODO 
* remove stuff like `xlnx,data-offset`
* init of device tree seems wrong

## Driver - spi spi-oc-simple
* branch - [openrisc-4.12-spi-oc-simple](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-spi-oc-simple)

SPI for the oc simple core.  There is another core spi-oc-tiny already in the kernel.  It doesn't have all the features on spi-oc-simple

### TODO

* Need to remove dependency on cpuinfo used to get frequency and calc baudrate 
* Need review from drivers team (gregkh)

## Driver - usb host ohs900
* branch - [openrisc-4.12-usb-ohs900](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-usb-ohs900)

USB host interface or opencores usb host. 

## Driver - dma wbstreamer
* branch - [openrisc-4.12-dma-wbstreamer](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-dma-wbstreamer)

DMA driver using the wishbone streamer core from Olof

## Driver - ps2 oc
* branch - [openrisc-4.12-ps2-oc](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-ps2-oc)

PS2 driver from stefan
  
# Driver - char scet
* branch - [openrisc-4.12-char-scet](https://github.com/stffrdhrn/linux/commits/openrisc-4.12-char-scet)

Not sure what this is, it mentions arc  timer