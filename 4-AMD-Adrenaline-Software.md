The working version of Adrenaline Software as of 10-11-22 is 22.5.1 WHQL

Not all features work, but this guide will cover the ideal setup so far.

# Installation

Download the Adrenalin Software:

[Guru3D - AMD Adrenaline 22.5.1 WHQL](https://www.guru3d.com/files-details/amd-radeon-software-adrenalin-22-5-1-whql-driver-download.html)

installing the driver will fail as it won't be able to find a compatible graphics card. However, inside the C:\AMD folder search for CCC2_Install.exe and install it. (This will in fact install with no errors)

# Configuring Adrenaline Software

Open the Adrenaline Software by **right-clicking Desktop background > Show More Options > AMD Software:Adrenaline Edition**

## Image Sharpening

Click the Gear icon on top-right, go to the **Graphics** tab, enabled **Radeon Image Sharpening** - leave at default of 80

## Color Correction

Click the **Display** tab. If connected with external monitor, make sure the display with the "AMD Custom GPU 0405" is selected. On the right-hand side, enable "Custom Color" as well as "Color Temperature Control". Use this values:

**Color Temperature**: 5900
**Brightness**: 7
**Hue**: 0
**Contrast**: 107

## Fixing Touch-Screen Accuracy

While still inside of the **Display** tab, go to the bottom left. Click **Launch Control Panel** next to "Adjust EDID Settings". This will open a new window, click the **...Advanced** and under the **DGMA** tab, enable the **AMD Custom GPU 0405** and set the **Aperture Size** to 128. Click **Apply** and it will prompt to reboot to take effect.

