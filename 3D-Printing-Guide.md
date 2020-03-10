# Quince Orchard 3D Printing Guide

## Introduction
***
### Resources
- Discord: [https://discord.gg/Fb4UpUj](https://discord.gg/Fb4UpUj)
	- MCPS blocks Discord on all of the school system's networks county-wide. To join, you can either use your phone's cellular connection to open the link or connect your device to a Personal Hotspot and access it that way. Alternatively, you could join at home using the aforementioned link or bypass the county's restrictions with a VPN. A Discord account will be required to fully join the server.
- Prusa Software and Drivers: [https://www.prusa3d.com/drivers/](https://www.prusa3d.com/drivers/)
- Ultimaker Cura:[https://ultimaker.com/software/ultimaker-cura](https://ultimaker.com/software/ultimaker-cura)
	- Cura may requrie custom configurations available for download on Prusa's software and drivers page.
- Simplify3D's Print Quality Troubleshooting Guide:  [https://www.simplify3d.com/support/print-quality-troubleshooting/](https://www.simplify3d.com/support/print-quality-troubleshooting/)
- 3DPrintingDB: [https://3dprintingdb.com/](https://3dprintingdb.com/)

### 3D Printing Hierarchy
**To be implemented at a later time.**

### Material Types
While there are many other material types, the materials listed here are what you will find in the school.

#### PLA

![Prusament PLA Jet Black Filament](https://files.catbox.moe/zezilf.jpg)

PLA is the most common type of material used in 3D Printing. It is easy to print with and prints made from it can be extremely detailed. The downside to this though is that PLA isn't that durable. Since this is the case, PLA filament is ideal for artistic prints and prototyping.

#### PETG

![Prusament PETG Carmine Red Filament](https://files.catbox.moe/gdjpn6.jpg)

PETG is a flexible, durable material that is essentially the divine hybrid between PLA and ABS/ASA. Unlike ABS/ASA, PETG, while being almost as strong as two, is non-toxic and does not run in to many of the print issues that ABS/ASA does. In regards to PLA, PETG tends to ooze more so it's not viable for highly detailed prints but it can do pretty well when compared to ABS/ASA.

#### BVOH
**BVOH won't be used until the MMU2S Upgrade is purchased and installed as in order to use BVOH, multi-filament extrusion is a requirement.**

![Verbatim BVOH Soluble Support Filament](https://files.catbox.moe/vjv9fn.jpg)

BVOH is a water-soluble support material that prints better than others. Due to it being a water-soluble material, BVOH is expensive (about $80 for 500g) so it should be used wisely. Using a soluble interface when printing with soluble supports is often wise as it allows for less of the material to be used by only adding soluble material where the print comes into contact with the supports. The downside to BVOH though is that it must be stored in a dry environment at all times due to its soluble nature.

#### Cleaning Filament

![Inland 3D Printer Cleaning Filament](https://files.catbox.moe/ug7pv7.jpg)

As the name implies, this filament is used to clean the nozzle. To use it, simply cut an appropriately sized strand of it and load it into the printer until it's gone.

### 3D Printing File Formats

#### What is an STL?
An STL file is a lossy file format that is widely used for rapid prototyping, 3D printing and computer-aided manufacturing.

#### What is a 3MF?
A 3MF file is is an XML-based data format designed for using additive manufacturing, including information about materials, colors, and other information that cannot be represented in the STL format. 
[See this video for a more detailed explanation](https://www.youtube.com/watch?v=BABdR9d8Cp4).

## Printing
***
### The 3D Printing Process
Put as simply as possible, the 3D printing process goes as follows:
1. Design a 3D model using CAD and export it as an STL or obtain an STL file you want to print online
2. Get your designed file approved for printing by a (Sub-)3D Printer Manager
2. Turn your STL file into machine code using a slicing software if you are identified as printer proficient or give your STL file to a (Sub-)3D Printer Manager to slice for you
3. A (Sub-)3D Printer Manager will start your print

In the event that your print fails:
5. A (Sub-)3D Printer Manager will troubleshoot
6. The last few steps are repeated until successful

### How to convert your Autodesk Inventor Project (IPT) into an STL
You may have noticed that the IPT filetype was not mentioned in the prior section. This is because the IPT file format is not supported by 3D Printing Software. In order to print your 3D Design you will first need to export it as an STL.

1. Open your part in Autodesk Inventor 
2. Open the file menu which is located at the top left of your screen 
3. Click "Export", then "CAD Format"
4. Open the drop down menu, click "Save as type" and select the last option, "STL Files"
5. Your project must to have a descriptive name as well as your or your group's last names at the end(ex. Wingdesign_Pence.stl)