# Overview

  The ```Invoke-TunerCleanup``` function presents you with a gridview list of installed Appx packages on a Windows 10 machine.  You must be logged on with local administrator rights, and running the PowerShell commands in an Administrator console.

# Lab Setup

* Windows 10 Professional/Education/Enterprise 1803 or later.
* Local administrator rights
* Tuner module is installed

# Lab 1

1. Open a PowerShell console using "Run as administrator"
2. Type ```Invoke-TunerCleanup -GridSelect``` and press Enter.
3. Select one or two rows for now only, and click OK (bottom-right of gridview).  Some common selections might include **Microsoft.BingWeather** or **Microsoft.SkypeApp**.
4. After the changes are processed, click the Start Menu and review the changes.

# Lab 2

1. In the same PowerShell console, type ```Invoke-TunerCleanup``` (without -GridSelect) and press Enter.
2. After the changes are processed, click the Start Menu and review the changes again.

# Summary

  Some applications may persist if you perform these steps on other builds of Windows 10.  If this becomes a problem, please submit the details in this Github repository using the "Issues" link above.