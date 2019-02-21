# Welcome to the Tuner wiki!

## Lab Demo

1. Launch a Windows 10 virtual machine (Hyper-V, VMware, VirtualBox, etc.)
2. Log in with local administrator rights
3. Open a PowerShell console: Right-click, "Run as Administrator"

```powershell
Set-ExecutionPolicy ByPass -Force
```

```powershell
Install-Module tuner
```
(answer "Y" to all prompts during the module installation)

```powershell
Invoke-TunerQuickSetup -Configuration SysAdmin -NewName "W10-001" -BGInfo
```

4. You will see a few prompts and a gridview form will be presented for you to select Appx packages to remove.  Common examples you can select are Windows Photos, XBox and Zune packages. After that, chocolatey packages will be installed, PowerShell modules will be installed, patches will be downloaded and installed, the computer will be renamed to "W10-001" and rebooted.

5. After the reboot, log back in.

## Post Installation 

1. Click the Start Menu and review the installed applications.
2. Open a PowerShell console and type ```Get-Module -ListAvailable``` to see which modules are installed.

