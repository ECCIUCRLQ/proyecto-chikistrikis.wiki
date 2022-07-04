# Device Driver

A device driver is a piece of software that allows an operating system and a device to communicate with each other. (Microsoft, 2021).

In Linux using a character device is the easiest way to communicate with a module (driver). (Kutkov, 2018). A Character Device is one with which the Driver communicates by sending and receiving single characters. (Keren, n.d).

### Function Driver

Function drivers are those that communicate directly to the device. (Microsoft, 2021).

### Filter Driver

Filter drivers are those that perform auxiliary processing. (Microsoft, 2021).

# Kernel Libraries

In order to insert modules into the Linux kernel some libraries must be included into the program. Those are:

### Linux kernel library

<linux/kernel.h>

### PCI Driver Related

<linux/module.h>

<linux/pci.h>

### Character Device Related

<linux/device.h>

<linux/init.h>

<linux/fs.h>

<linux/cdev.h>

<linux/uaccess.h>

# Linux Kernel Commands

insmod (module-name) - install loaded kernel module

lsmod - list loaded kernel modules

modinfo (module-name) - displays information about a loaded kernel module

rmmod (module-name) - unload loadable kernel module

# Implementing a PCI Device Driver

Each PCI Device requires a basic set of registers, these are mapped to the memory of the device and are available for reading and writing.

### Important Registers

Vendor ID and Device ID contain valid information about the hardware’s vendor.

Command registers, these define some capabilities.

Status register contains different events of the PCI bus and is filled by the hardware.

Class code contains the device class.

Base Address Registers, these are used for Input/Output operations.

### PCI Interrupts

Hardware may generate interruptions on receiving data, errors, state changes, etc…

There are two types of PCI interrupts, INTx, which are the old classic way, and MSI/MSI-X which are more modern and optimal than INTx.

# References

[Edoceo - Module Commands](https://edoceo.com/sys/kernel-modules)

[Ernesto Ulate Ramírez - PCI Driver](https://drive.google.com/file/d/1HJH5QXc6Vq-CjpyutNHL_0jMnbwRRAA3/view)

[Guy Keren - Character Device vs Block Device](http://haifux.org/lectures/86-sil/kernel-modules-drivers/node10.html)

[Microsoft - What is a driver?](https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/what-is-a-driver-)

[Oleg Kutkov - Simple Linux character device driver](https://olegkutkov.me/2018/03/14/simple-linux-character-device-driver/)
