# Overview

The ```Start-TunerPatching``` function leverages the **pswindowsupdate** module to scan, detect, download and install pending updates directly from the Microsoft Update site.  This function is invoked automatically when using ```Start-TunerQuickSetup```.  This exercise will install pending updates for a Windows 10 machine.

# Lab setup

* Windows 10 Professional, Education or Enterprise, 1803 or later
* Internet connectivity
* Local administrator rights
* Tuner module is installed

# Lab

1. Launch a Windows 10 virtual machine (Hyper-V, VMware, VirtualBox, etc.)
2. Log in with local administrator rights
3. Open a PowerShell console: Right-click, "Run as Administrator"

   ```powershell
   Start-TunerPatching
   ```
4. When the patch process has completed, repeat it again, just to be sure follow-on patches are also identified and installed.

5. Done.

# Review 

  Open the Settings app and click on Updates and Security.  Then click "Check for Updates".  You should find no updates waiting to be installed.

# Summary

  That was pretty simple.