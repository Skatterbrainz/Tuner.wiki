# Overview

The ```Invoke-TunerQuickSetup``` function leverages the other functions in the Tuner module to build and configure a Windows 10 computer with a set of default parameters.  This includes PowerShell environment settings, installed software, installed PowerShell modules, software updates, renaming the computer and more.

This exercise will configure a Windows 10 machine to suit a typical "system administrator" role.  This includes a preset list of applications, PowerShell modules and so forth.

# Lab setup

* Windows 10 Professional, Education or Enterprise, 1803 or later
* Internet connectivity
* Local administrator rights

# Lab

1. Launch a Windows 10 virtual machine (Hyper-V, VMware, VirtualBox, etc.)
2. Log in with local administrator rights
3. Open a PowerShell console: Right-click, "Run as Administrator"

   ```powershell
   Set-ExecutionPolicy ByPass -Force
   ```

   ```powershell
   Install-Module tuner
   ```

   Note: Answer "Y" to all prompts during the module installation

   ```powershell
   Invoke-TunerQuickSetup -Configuration SysAdmin -NewName "W10-001" -BGInfo
   ```

4. You will see a few prompts and a gridview form will be presented for you to select Appx packages to remove.  Common examples you can select are Windows Photos, XBox and Zune packages. After that, chocolatey packages will be installed, PowerShell modules will be installed, patches will be downloaded and installed, the computer will be renamed to "W10-001" and rebooted.

5. After the reboot, log back in.

# Review 

1. Open a CMD console (or PowerShell console) and type ```hostname``` to view the computer name.

2. Open a PowerShell console and type ```Get-PSRepository``` to verify PSGallery is "Trusted"

3. Type ```Get-Module``` to confirm PowerShellGet is 2.0.3 or later.

4. Click the Start Menu and review the installed applications.  You should find the following applications installed (latest versions available in Chocolately):

   * Microsoft Office 365 ProPlus
   * Microsoft Teams
   * 7-zip
   * Notepad++
   * Paint.net
   * VLC Player
   * Brave browser
   * Google Chrome browser
   * Google Backup and Sync client
   * TechSmith Jing (screen capture app)
   * KeePass
   * Visual Studio Code
   * Visual Studio Code - VSCode-Icons extension
   * Visual Studio Code - PowerShell extension
   * Visual Studio Code - MSSQL extension
   * Visual Studio Code - AzureRM-tools extension
   * Slack
   * Microsoft Azure Storage Explorer
   * Microsoft Remote Desktop Connection Manager
   * Git
   * Putty
   * Python runtime 3.7
   * TeamViewer client
   * Azure Powershell cmdlet library
   * WMI Explorer
   * Sysinternals Suite

5. Open a PowerShell console and type ```Get-Module -ListAvailable``` to see which modules are installed.  You should find the following added:

   * AzureRM
   * powerline
   * dbatools
   * carbon
   * platyps
   * pswindowsupdate
   * osbuilder

# Summary

Try the same function with other options.  Use ```Get-Help Invoke-TunerQuickSetup -Detailed``` to see all the parameters and examples available.