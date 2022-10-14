Welcome to the Steamdeck-Ultimate-Windows11-Guide wiki!

# Disclaimer: PLEASE READ
This guide is a personal reference material that you can choose to follow at your own risk - and the risk of your hardware.
I am not responsible for any damage that this may or may not cause.

# !! FAQ !! - Please Read this before Proceeding!

## *How is the gaming performance in Windows versus SteamOS ?*

This will vary based on a lot of factors(what other apps you have included in Windows outside of this guide, what build of Windows you are using, etc) but typically in community testing, benchmarks perform similar, if not better, than their SteamOS counterparts. 

## *How is Battery Life in Windows versus SteamOS ?*

Again this will vary based on your system, but if you follow this guide, very comparable! I don't have any fancy benchmarks to show you here, just personal experience.

## *Is there fan control for Windows ?*

No! You can however, set the fan to 0% idle, which will make it quiet, this is covered in the "Windows OS Tweaks" section of the guide.

## *Is there anything that SteamOS can do that Windows cannot ?*

Yes. 
* Windows GPU drivers at this time do not have hardware codecs, which means game streaming performance is not as good as SteamOS when using things like SteamLink, Moonlight, Parsec, etc to a host machine. 
* You cannot use the SteamDeck as a remote streaming host. Windows also doesn't have full control of all CPU cores, or GPU clocks. You can however, modify refresh rate and TDP, more about that later in the guide.

## *Why Windows 11? Why Not Windows 10 ?*

You can still follow 99%(guestimation) of this guide with Windows 10.

Windows 11 is the SteamDeck Windows Community's more popular choice from testing experience. Typically we have found that Windows 11 provides better touch accuracy, a touch keyboard that moves apps out of the way instead of overlaying them and better support for Bluetooth. 

## *Will installing Windows modify my BIOS, or mess up my hardware ?* 

No, you can always revert back, as long as you have a spare USB flash drive and another computer, you can always reinstall SteamOS from scratch using the Recovery Image provided by Valve:

[Steam Deck Recovery](https://help.steampowered.com/en/faqs/view/1B71-EDF2-EB6D-2BB3)

## *Is official dual boot available ?* 

No, you can check here to see if this guide is outdated and incorrect and it is in fact available:

[Valves Windows Resources](https://help.steampowered.com/en/faqs/view/6121-eccd-d643-baa8)

## *Can you Dual Boot ?* 

Yes, if your hard drive is 256GB or 512GB(or greater), please proceed to follow the guide.

## *Can I still Dual Boot if I have the 64GB version of the SteamDeck ?* 

Unfortunately, Windows 11 requires a minimum of 52GB of free space. If you can find a way around this(such as a custom build of Windows), then you can install it side-by-side, with very little space left.

## *How else can I install Windows if I only have 64GB ?* 

Be warned that if you do this, you will not be able to perform any SteamOS firmware updates, this includes the SteamOS dock(there have been reports of people that have successfully "flashed" the firmware without SteamOS, but it is a risky process and this guide will not be covering that). You will need to erase the SteamDeck partition completely before proceeding with Windows install. This guide will not cover that process, but if you use G-Parted or another similar Partition Tool, then you can erase the SteamOS partition and proceed to install Windows with a USB Flash Drive.
