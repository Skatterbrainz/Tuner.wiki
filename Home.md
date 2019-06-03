# Tuner / PowerShell Module Guide

## What is Tuner?

Tuner is aimed at making it a little quicker to configure a desired state Windows 10 machine using some simple powershell scripts and modules.  This is often helpful when building standalone lab machines (virtual guests), and rebuilding personal devices.  

* Remove built-in apps (provisioned and user-based Appx packages)
* Configure PowerShell repository to trust PSGallery and update PowerShellGet
* Install standard applications based on named roles (Configurations) via Chocolatey
* Install standard PowerShell modules (optional)
* Automatically install updates (optional)
* Install and enable BGInfo desktop mods (optional)
* Set the default time zone (optional)
* Rename the computer (optional) and restart
* Clean up local disks

## Installation

To install the module:
```powershell
Install-Module tuner
```

To Update the module (does not remove older versions):
```powershell
Update-Module tuner
```

To Update the module with _only_ latest version installed (recommended):
```powershell
Uninstall-Module tuner -AllVersions -Force
Install-Module tuner
```

## Documentation

Refer to https://github.com/Skatterbrainz/Tuner/blob/master/Docs/

## Demos

Click on the links to the right to read more about commands included in this module and how to use them.