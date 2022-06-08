## PCI bus

The PCI (Peripheral Component Interconnect) bus was defined to establish a high performance and low-cost local bus that would be used throughout several generation of products. It offers speeds of 132 MB/s (32-bit at 33 MHz) to 528 MB/s (64-bit at 66 MHz) and its bus component and add-in card interference are processor independent. The main disadvantage of the PCI bus is the limited number of electrical loads it can drive. One PCI bus can drive a maximum of 10 loads. Also, it is important to mention that these devices are inherently little-endian, which means that all multiple byte fields have the least significant values at the lower addresses.

## Configuration Space

All PCI devices, excluding the host bus bridges, are required to provide 256 bytes of configuration register for the Configuration Address Space. Operating systems must provide a mechanism that allows access to the PCI configuration space. There are two mechanisms, but only the first one will be mentioned, because the second is only provided for backwards compatibility.

## Configuration Space Access mechanism #1

To access the configuration space, two 32-bit input/output (I/O) locations are used, the first location (0xCF8) is named CONFIG_ADDRESS, and the second (0xCFC) is called CONFIG_DATA. CONFIG_ADDRESS specifies the configuration address that is required to be accesses, while accesses to CONFIG_DATA will actually generate the configuration access and will transfer the data to or from the CONFIG_DATA register. The CONFIG_ADDRESS is a 32-bit register with the format shown on image 1.

<img width="544" alt="Config_adress" src="https://user-images.githubusercontent.com/104535194/172526913-cdaf896f-c92c-4292-bd97-3eda4092c97e.png">

Image 1: Format of CONFIG_ADDRESS

Bit 31 is used to determine when accesses to CONFIG_DATA should be translated to configuration cycles. Bits 23 through 16 allow the configuration software to choose a specific PCI bus in the system. Bits 15 through 11 select the specific device on the PCI Bus. Bits 10 through 8 choose a specific function in a device (if it supports multiple functions). The least significant byte selects the offset into the 256-byte configuration space available through this method. Note: since all reads and writes must be both 32-bits and aligned to work on all implementations, the two lowest bits of CONFIG_ADRESS must always be zero.

## Memory mapped PCI Configuration Space access

### PCIE

The PCI Express is a backwards compatible, high performance, and general purpose I/O interconnect bus designed for a range of computing platforms (OSDev.org). Unlike the PCI, it uses a serial interface. 

The PCI Express bus extends the configuration space from 256 bytes to 4096 bytes and these have to be accessed using an enhanced configuration mechanism. In this mechanism, the memory address determines the segment group.