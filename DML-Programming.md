In Simics everything that is modeled, from devices to drivers, is done in C. To create a device in Simics, there are two options: create a C file with approximately 2000 lines of code, or use DML where those 2000 lines can be transformed to 200 lines of code. Knowing this, we can explain that DML functions like a translator to facilitate the creation of devices.

DML takes care of the initialization of the modules automatically when they are loaded into Simics. Each DML file mentioned in the module’s Makefile defines a Simics class automatically (Model Builder User’s Guide).

The class name is provide by the device statement at the beginning of the DML file.

    device my_device;

## Parameters
Parameters are compile-time constant-valued object members, the value of the parameters can only be set once.

A parameter can be set to a value of any of the following types:

    * Integer
    * Float
    * String
    * Bool
    * List
    * Reference
    * Undefined 

The **param** keyword must be used to declare the parameters.

    param BUFFER_SIZE = 256;

## Attributes
To define an attribute manually in DML requires an attribute declaration, name, type and type configuration.

A simple attribute holds the value of different data types and allows the attribute to be read and written without side effects.

    attribute input{
        param type = “s”;
        session int len;
    }

## Registers
Registers defined in DML files are automatically considered as object structure variables and attributes. The most important parameters for registers are their size and offset.

The default behavior of registers is to return the register value when reading and set the register value when writing. It can be changed by implementing the read and write methods (Model Builder User’s Guide).

In the next example it defines the size of the register as 4 which is mapped at offset 0x8 in his register bank.

    register size_of_bmp size 4 @ 0x8 { // Stores the size of the bmp archive.
        is write;
        param init_val = 0x0;
    }

## Banks

DML uses registers and banks to model hardware registers.  The registers are mapped into their banks with an offset and a size, also banks can contain registers without an offset.

An offset usually denotes the number of address locations added to a base address in order to get to a specific address.

A bank is an abstraction that is used to group registers in DML, also it is defined by using the keyword **bank**. A device can have one or more banks.

In the following example we can observe a bank containing some registers, as well as a parameter defined as a list for all base address registers.

    bank pci_config {

        /* This attribute should contain a list of all BAR registers */
        param base_address_registers = ["base_address_0"];
    
        register vendor_id { param init_val = 0x104C; } // Texas Instruments
        register device_id { param init_val = 0xAC10; } // PC Card Controller

        register base_address_0 @ 0x10 is (memory_base_address_32) {
            param size_bits = 18;
            param map_func = 1;
        }
        register base_address_1 @ 0x14 is (no_base_address_32);
        register base_address_2 @ 0x18 is (no_base_address_32);
        register base_address_3 @ 0x1C is (no_base_address_32);
        register base_address_4 @ 0x20 is (no_base_address_32);
        register base_address_5 @ 0x24 is (no_base_address_32);
    }

## References

[Simics Model Builder User's Guide](https://github.com/ECCIUCRLQ/proyecto-chikistrikis/blob/main/documents/Simics%20Model%20Builder%20User's%20Guide.pdf)

--------------------------------------------------------------------------------------------

[Return to Home](https://github.com/ECCIUCRLQ/proyecto-chikistrikis/wiki)