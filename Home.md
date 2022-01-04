++Welcome to the Embedded-C-C-Projects wiki!

# Creating simple Blinky project for STM32 if you are using Eclipse for Embedded C/C++

This repository is for installing the tools required for the ARM based MCUs, like STM32 or Atmel. Follow the steps one by one.

**This document assumes you have Linux with Eclipse for Embedded C/C++ installed on it already**

## Dependencies

**1. Install the build essential tools for ARM on linux (make,etc):**
```
$ sudo apt update
$ sudo apt install build-essential
```

**2. Install the dependencies next using the link**

https://eclipse-embed-cdt.github.io/plugins/prerequisites/

**Remarks: If you don`t know how to install java. Try to check the latest version and install It:**  
```
$sudo apt-get update
$sudo apt search open-jdk
```
try to install the (now)latest version `java-17-openjdk`
```
$sudo apt install openjdk-17-jdk -y
```
**3. To start your first stm32 based project follow the steps next in the link below:**

Make sure you have an St-link debugger or alternatively you are using an evaluation board with an on-board debugger.

https://eclipse-embed-cdt.github.io/tutorials/blinky-arm/

**4. Flashing the code using Openocd:**

If you followed step 1, Openocd is installed. NowCreate asymbolic link to the execuatble.
```
$ sudo ln -s .local/xPacks/@xpack-dev-tools/openocd/0.11.0-2.1/.content/bin/openocd /bin
``` 
let's allow unprivileged users to run OpenOCD by adding some udev rules in a file called stlink.rules.
```
sudo touch /etc/udev/rules.d/stlink.rules
```
Add the following lines into the file `/etc/udev/rules.d/stlink.rules` which we just created in the line above:
```
KERNEL=="tty[A-Z]*[0-9]", MODE="0666"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", MODE="0666"
```
then for establishing a connection with the board, find your board file by navigating to `~/.local/xPacks/@xpack-dev-tools/openocd/0.11.0-2.1/.content/scripts/board`
```
openocd -f board/YOURBOARD.cfg
```
Now connect to the OpenOCD server `$ telnet localhost 4444` and upload the program with the following commands: 
```
init
reset init
halt
flash write_image erase myprogram.elf
exit
```
**5. For creating the project using stm32cubel0**
[[Link Text|Using STM32Cubelo package for Easy templates]]
[Follow this link](Using STM32Cubelo package for Easy templates)

**For Atmel MCUs (STEPS WILL BE UPLOADED SOON)**

## Other Links for Guidance:

1. [What are makefiles and how to read and create them](https://www.shawndsilva.com/blog/embedded%20systems/Makefiles-for-Embedded-Systems.html)

2. [What is Eclipse for Embedded](https://projects.eclipse.org/projects/iot.embed-cdt)
