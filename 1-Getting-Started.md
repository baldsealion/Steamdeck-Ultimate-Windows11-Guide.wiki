# Windows 11 Installation Information

Currently, the current recommended version of Windows 11 is 22H2

The recommended method to install Windows is to either install it onto the internal Solid State Drive, or connect an external Solid State Drive. For a quick tutorial on this, please follow the YouTube guide here(**NOTE:** you will need at least 1 USB flash drive): 

[Steam Deck | Setting up Dual Boot with Windows and SteamOS!](https://youtu.be/3Pfo_q4agCw)

Using a microSD is **NOT recommended** for installation of Windows. You can see more about that below*

# Valve's Official SteamDeck Drivers

After installing Windows, please install all the latest drivers from Valve. Follow all of their instructions, located here: 

[Steam Deck - Windows Resources](https://help.steampowered.com/en/faqs/view/6121-ECCD-D643-BAA8)



# Why microSD is a Bad Idea


***If you read all of the below information and still want to proceed with a microSD install, I cannot assist you in doing so, or really assist in support**(ex. I cannot help troubleshoot your random BSODs)

microSD on Windows I think can be summed up in 3 major issues:

1. The blocks get corrupted after too much writing(really these devices aren't meant to write to so often). Even if the blocks don't get corrupted, the operating system files are at a much higher risk to fail a write and get corrupted. Once you have corrupt system files, you might as well start over(sure you can do sfc /scannow or dism /online etc to try and fix the issue, but it's still just duct tape on a burst pipe).

2. Windows is inherently terrible at managing your microSD hardware. You will get occasional, unwanted ejects. If your operating system is on it, it's time for a complete system crash!(ex. BSOD, unexpected reboot, etc). Some drivers work better than others, but this is definitely a Windows issue.

3. Your bottleneck will always be your microSD. microSDs are inherently terrible at random read/write processes, which Windows uses frequently.


Below are some technical performance benchmarks using CrystalDiskMark from the SteamDeck Windows community for you to digest(**NOTE:** Not all benchmarks were performed with the same specifications):

## Internal NVME - Samsung PM991A 1TB
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/NVME_SamsungPM991A_DiskMark64.png)

## SteamDeck Stock eMMC 64GB 
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/eMMC_DiskMark64.png)

## External USB - SanDisk
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/ExternalSSD_DiskMark64.jpg)

## microSD - Integral Ultima Pro
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/IntegralUltimaPro_DiskMark64.png)

## microSD - Samsung Evo Select
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/SamsunEvoSelect_DiskMark64.png)

## microSD - SanDisk Extreme
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/SanDiskExtreme_DiskMark64.png)

## microSD - SanDisk Ultra
![](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/blob/main/Wiki/Images/SanDiskUltra_DiskMark64.png)