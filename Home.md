<a name="top"></a>
## Introduction 
HP OneView is a fresh approach to converged infrastructure management, inspired by the way you expect to work, with a single integrated view of your IT infrastructure. While HP OneView provides an easy and intuitive web user interface, not all administrators like to manage their infrastructure with a GUI.

This library provides HP OneView management capabilities for Windows PowerShell. The library can be used as either a CLI or using the core cmdlets to call from wrapper scripts. The core cmdlets are:

This PowerShell module provides access into the HP OneView REST API with CMDLETs that can be used like a CLI, or scripting interface to automate certain functions. To begin, make sure you have the [latest version](https://github.com/HewlettPackard/POSH-HPOneView/releases).

This PowerShell module requires the following minimum versions:

**Table 1. Requirements**

Library | Components | Version
--------|---------------------|-----
HPE OneView 1.10|Windows Management Framework (WMF) |     3.0
HPE OneView 1.10|.Net Client Framework |     4.0
HPE OneView 1.20|Windows Management Framework (WMF) |     3.0
HPE OneView 1.20|.Net Client Framework |     4.0
HPE OneView 2.00|Windows Management Framework (WMF) |     4.0
HPE OneView 2.00|.Net Client Framework |     4.6

**NOTE:**  We have tested this module with Windows Management Framework 4 that ships with Windows 8.1/8.1 Update and have found no issues.

The installer will verify if your system does not meet the minimum requirements, and provides method to obtain them.

Once the package has been installed, you can launch the HP OneView CLI shotcut from your Start Menu. Or you can choose to import the module dynamically in your PowerShell runtime by simply calling

**Table 2. Import Library Command**

HPE OneView POSH Library | Command
---------------------|-----
1.06 Library | import-module HPOneView 
1.10 Library | import-module HPOneView.110
1.20 Library | import-module HPOneView.120
2.00 Library | import-module HPOneView.200

There are 5 primary CMDLETs to interact with the HP OneView appliance:

* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Connect-HPOVMgmt</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Send-HPOVRequest</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">New-HPOVResource</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Set-HPOVResource</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Remove-HPOVResource</a>

The `Connect-HPOVMgmt` CMDLET will authenticate you to the requested appliance. From there, a variable `$ciMgmtSessionId` (Type `[PSCustomObject]`) is created in your PowerShell runtime environment that other CMDLETs will use.  This object contains a property called `sessionId` which contains the authenticated users REST API session token that the internal `RestClient` function uses to add the required `auth` HTTP header.

Once completed, you can either close out of your PowerShell console, or issue the `Disconnect-HPOVMgmt` CMDLET to terminate your session, and return you back to your PowerShell consoles prior state.

***
<div align=right><a href="#Top">Top</a></div>
## Sample Scripts

To ease the use of the HP OneView PowerShell library, we have included a number of sample scripts administrators can use to quickly get familiar with the capabilities of the library.  The sample scripts are part of the Source Code and installer.  Depending on which installation selection you chose (Just You, or For Everyone), there is a Samples directory that contain all of the sample scripts.  By no means are they exhaustive, but will help you get more familiar with the library.

Sample Scripts location for **All Users** installation (Click on image for larger view):
<a href="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/HPOneView_POSH_All_Users_Samples.png" target="_blank">
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/HPOneView_POSH_All_Users_Samples.png" alt="" width="615" height="470" /></a>

Sample Scripts location for **Just Me** installation (Click on image for larger view):
<a href="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/HPOneView_POSH_Just_Me_Samples.png" target="_blank">
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/HPOneView_POSH_Just_Me_Samples.png" alt="" width="615" height="470" /></a>

Others have contributed example scripts to further automate management within the infrastructure.  Please use the following links to see other examples not included within the library Samples directory.

* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Rename-LANnetworks" target="_blank">Rename-LANNetwork</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-BladeSystemInventory" target="_blank">Get-BladeSystemInventory</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-Export-OVResources" target="_blank">Import/Export-OVResources</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Automate-Appliance-Backup" target="_blank"> Automate Appliance Backup</a>


***
<div align=right><a href="#Top">Top</a></div>
## Additional Resources

#### HP OneView Python Library
* <a href="https://github.com/HewlettPackard/python-hpOneView" target="_blank">HP OneView Python library source code, updates and issues tracker</a>

#### HP OneView Documentation on the HP Enterprise Information Library
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Release Notes</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Support Matrix</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Installation Guide</a> 
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView User Guide</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Online Help</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView REST API Reference</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Firmware Management White Paper</a>
* <a href="http://www.hp.com/go/OneView/docs" target="_blank">HP OneView Deployment and Management White Paper</a>

#### HP Virtual Connect Documentation
* <a href="http://www.hp.com/go/VirtualConnect" target="_blank">Virtual Connect Command Line User Guide</a>
* <a href="http://www.hp.com/go/VirtualConnect" target="_blank">Virtual Connect Enterprise Manager User Guide</a>
* <a href="http://www.hp.com/go/VirtualConnect" target="_blank">Virtual Connect Enterprise Manager Command Line User Guide</a>

#### HP OneView Community
* <a href="http://www.hp.com/go/oneviewcommunity" target="_blank">HP OneView Community Forums</a>

Learn more about HP OneView at <a href="http://hp.com/go/HPOneView" target="_blank">hp.com/go/HPOneView</a>
***
<div align=right><a href="#Top">Top</a></div>