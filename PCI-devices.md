## PCI bus

The PCI (Peripheral Component Interconnect) bus was defined to establish a high performance and low-cost local bus that would be used throughout several generation of products. It offers speeds of 132 MB/s (32-bit at 33 MHz) to 528 MB/s (64-bit at 66 MHz) and its bus component and add-in card interference are processor independent. The main disadvantage of the PCI bus is the limited number of electrical loads it can drive. One PCI bus can drive a maximum of 10 loads. Also, it is important to mention that these devices are inherently little-endian, which means that all multiple byte fields have the least significant values at the lower addresses.

## Configuration Space

All PCI devices, excluding the host bus bridges, are required to provide 256 bytes of configuration register for the Configuration Address Space. Operating systems must provide a mechanism that allows access to the PCI configuration space. There are two mechanisms, but only the first one will be mentioned, because the second is only provided for backwards compatibility.

## Configuration Space Access mechanism #1

To access the configuration space, two 32-bit input/output (I/O) locations are used, the first location (0xCF8) is named CONFIG_ADDRESS, and the second (0xCFC) is called CONFIG_DATA. CONFIG_ADDRESS specifies the configuration address that is required to be accesses, while accesses to CONFIG_DATA will actually generate the configuration access and will transfer the data to or from the CONFIG_DATA register. The CONFIG_ADDRESS is a 32-bit register with the format shown on image 1.

<img width="544" alt="Config_adress" src="https://user-images.githubusercontent.com/104535194/172526913-cdaf896f-c92c-4292-bd97-3eda4092c97e.png">
Image 1: Format of CONFIG_ADDRESS

