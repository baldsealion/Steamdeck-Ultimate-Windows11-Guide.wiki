This section will go over specific Windows Operating System tweaks that are necessary for the system to function well

# Adjust Scaling
In Windows, the default Scale is set to 125% - this will result in some windows not fully being displayed on screen. 

Right-click the Desktop background and choose **Display Settings** 
and under **Scale & Layout** change **Scale** from 125% to 100%

# Fix Sleep Mode - Disabling Hibernation
Hibernation is unnecessary, consumes space and can cause issues with Sleep mode on the Steamdeck. Run Command Prompt as Administrator and enter the following:

`powercfg.exe -hibernate off`

# Reduce Fan Noise

You can reduce fan noise by setting the idle minimum to 0% - Run Command Prompt as Administrator and enter the following:

`PowerCfg /SETACVALUEINDEX SCHEME\_CURRENT SUB\_PROCESSOR IDLEDISABLE 000`

`PowerCfg /SETACTIVE SCHEME\_CURRENT`


# Replace On-Screen Keyboard with Touch Keyboard

Download and run the latest version, right-click the file and choose "Run as Administrator"

[ReplaceOSK Releases](https://github.com/Lulech23/ReplaceOSK/releases)

# Disabling User Account Control(OPTIONAL)
This is optional because it can pose a security risk. This prevents constant pop-ups when installing software, or when launching any programs that have to "Run as Administrator". However, this can make the Steamdeck experience in Windows much more enjoyable.

Open **Control Panel > User Accounts > User Accounts > Change User Account Control Settings**
Change the slider all the way down to the bottom to **Never Notify** - Click **OK** and reboot to take effect

# Disabling Windows Upgrades/Feature Updates
Windows has in the past had a history of breaking Valve's drivers(ex. Audio Drivers broken in 22H2). Valve usually provides an updated driver, but it is not an immediate thing. To be safe, it is likely best to use InControl to disable feature updates using InControl. 

All you do is simply download the software, run it and click the button to block updates. No further action is necessary. This will not stop Windows Security Updates from installing(if wanted, use O&O Shutup for that, discussed below):

[GRC Software - InControl](https://www.grc.com/incontrol.htm)

# Disabling Windows Telemetry(and all Windows Updates -- OPTIONAL)
As previously mentioned, if you would like to disable updates entirely, or just block Windows Telemetry, or both, you can use O&O Shutup to do so. Note that disabling Windows updates entirely, does increase the security risk on your Steamdeck.

Download, install and run O&O Shutup. Search in the top-right for Telemetry and toggle all to be blocked. Do the same for automatic updates if you would like:

[O&O Shutup 10++](https://www.oo-software.com/en/shutup10)

# Remove/Disable Windows Defender Completely(OPTIONAL)
Major security risk -- so entirely optional. For this I won't provide "easy" instructions because it's not recommended for the average user, but the instructions below will do this(disabling Real-Time protection stuff in normal Windows, won't completely disable it):

Boot into Safe Mode and open Registry Editor

Navigate to HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Service

Change the following folders key "Start" DWORD to value "4"

Sense
WdBoot
WdFilter
WdNisDrv
WdNisSvc
WinDefend

Once done restart back to normal boot




