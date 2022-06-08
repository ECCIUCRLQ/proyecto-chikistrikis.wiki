A bitmap is a collection of structures containing a header, a logical palette, and an array of bits. It is used to store images. (Microsoft)

- The header contains detailed information of the device on which the rectangle of pixels was created, such as the resolution of the device, the dimensions of the rectangle, and the size of the array of bits.

- The logical palette specifies the RGB intensity of values of each color in the display device.

- The array of bits defines the relationship between the pixels in the bitmapped image and the entries in the logical palette.

## BMP structure

|Description            |Bytes |
|-----------------------|------|
| Identifier - “BM”     |2     |
| File Size             |4     |
| Reserved              |4     |
| Data Offset           |4     |
| Size                  |4     |
| Width (in pixels)     |4     |
| Height (in pixels)    |4     |
| Planes                |2     |
| Bit Count             |2     |
| Compression           |4     | 
| Image Size            |4     |
| Horizontal Resolution |4     |
| Vertical Resolution   |4     |
| Colors Used           |4     |
| Important Colors      |4     |

## Color depth

Color depth measures an individual image's pixel to accurately represent colors. It is measured in bits-per-pixel or bpp. (Hiwarale)

BMP supports from 1-bit and up to 32-bit color depth.

|Bits-per-pixel|Depth                         |
|--|------------------------------------------|
|1 | Up to 2 different colors (monochromatic) |
|2 | Up to 4 different colors                 |
|4 | Up to 16 different colors                |
|8 | Up to 256 different colors               |
|16| Up to 65536 different colors             |
|32| Up to 4,294,967,296 different colors     |

Color depth affects the final file size, the more the color depth available the larger the file. So compression is really important. (Bourke)

 ## Bitmap storage

Bitmap files use the little-endian system to store its values. (Hiwarale)

Bitmap files are often stored in a RAW format, this means that information is stored byte after byte, row by row. (Bourke)

## References

 [FILEFORMAT. - BMP](https://docs.fileformat.com/image/bmp/)

 [Hiwarale, U. - Bits to Bitmaps: A simple walkthrough of BMP Image Format](https://medium.com/sysf/bits-to-bitmaps-a-simple-walkthrough-of-bmp-image-format-765dc6857393)

 [Microsoft. - About Bitmap](https://docs.microsoft.com/en-us/windows/win32/gdi/about-bitmaps)

 [Liesch, M. - THE BMP FILE FORMAT](http://www.ece.ualberta.ca/~elliott/ee552/studentAppNotes/2003_w/misc/bmp_file_format/bmp_file_format.htm)

 [Bourke, P. - A Beginners Guide to Bitmaps](http://paulbourke.net/dataformats/bitmaps/)

--------------------------------------------------------------------------------------------

[Return to Home](https://github.com/ECCIUCRLQ/proyecto-chikistrikis/wiki)