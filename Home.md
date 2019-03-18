<a name="top"></a>
## Introduction 
HPE OneView is a fresh approach to converged infrastructure management, inspired by the way you expect to work, with a single integrated view of your IT infrastructure. While HPE OneView provides an easy and intuitive web user interface, not all administrators like to manage their infrastructure with a GUI.

This library provides HPE OneView management capabilities for Windows PowerShell. The library can be used as either a CLI or using the core cmdlets to call from wrapper scripts. The core cmdlets are:

This PowerShell module provides access into the HPE OneView REST API with CMDLETs that can be used like a CLI, or scripting interface to automate certain functions. To begin, make sure you have the [latest version](https://github.com/HewlettPackard/POSH-HPOneView/releases).

This PowerShell module requires the following minimum versions:

**Table 1. Requirements**

Library | Components | Version
--------|---------------------|-----
HPE OneView 4.00 |Windows Management Framework (WMF) |     4.0
HPE OneView 4.00 |.Net Client Framework |     4.6**
HPE OneView 4.00 |HPE OneView/HPE Synergy | 4.00 or newer
HPE OneView 4.10 |Windows Management Framework (WMF) |     4.0
HPE OneView 4.10 |.Net Client Framework |     4.6**
HPE OneView 4.10 |HPE OneView/HPE Synergy | 4.10 or newer
HPE OneView 4.20 |Windows Management Framework (WMF) |     4.0
HPE OneView 4.20 |.Net Client Framework |     4.6**
HPE OneView 4.20 |HPE OneView/HPE Synergy | 4.20 or newer
All|[FormatPX](https://github.com/KirkMunro/FormatPx/releases) |v1.1.2.12 or greater***
All|[SnippetPX](https://github.com/KirkMunro/SnippetPX/releases) |v1.0.2.13 or greater***

__**NOTE:__ Windows Server 2008 R2 SP1 will be required to install the 4.6 .Net Client Framework.

__***NOTE:__ Already included within the Signed Installer.

**Table 2. Deprecated releases**

Library | Components | Version
--------|---------------------|-----
HPE OneView 1.20|Windows Management Framework (WMF) |     3.0
HPE OneView 1.20|.Net Client Framework |     4.0
HPE OneView 1.20| HPE OneView |     1.20 or newer
HPE OneView 2.00|Windows Management Framework (WMF) |     4.0
HPE OneView 2.00|.Net Client Framework |     4.6**
HPE OneView 2.00| HPE OneView |     2.00 or newer
HPE OneView 3.00|Windows Management Framework (WMF) |     4.0
HPE OneView 3.00|.Net Client Framework |     4.6**
HPE OneView 3.00|HPE OneView/HPE Synergy | 3.00 or newer
HPE OneView 4.00*|Windows Management Framework (WMF) |     4.0
HPE OneView 4.00*|.Net Client Framework |     4.6**
HPE OneView 4.00*|HPE OneView/HPE Synergy | 3.00 or newer

__*NOTE:__ These libraries are now in maintenance mode, and only critical fixes will be released.

The installer will verify if your system does not meet the minimum requirements, and provides method to obtain them.

Once the package has been installed, you can launch the HPE OneView CLI shortcut from your Start Menu. Or you can choose to import the module dynamically in your PowerShell runtime by simply calling

**Table 3. Import Library Command**

HPE OneView POSH Library | Command
---------------------|-----
1.20 Library | Import-Module HPOneView.120
2.00 Library | Import-Module HPOneView.200
3.00 Library | Import-Module HPOneView.300
3.10 Library | Import-Module HPOneView.310
4.00 Library | Import-Module HPOneView.400
4.10 Library | Import-Module HPOneView.410
4.20 Library | Import-Module HPOneView.420

There are 5 primary CMDLETs to interact with the HPE OneView appliance:

* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Connect-HPOVMgmt</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Send-HPOVRequest</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">New-HPOVResource</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Set-HPOVResource</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt" target="_blank">Remove-HPOVResource</a>

The `New-HPOVResource`, `Set-HPOVRequest` and `Remove-HPOVResource` Cmdlets are mainly for callers to perform Create, Update and Delete operations where a native Cmdlet hasn't been developed.  The following diagram is an example of flow, where `Send-HPOVRequest` is the main Cmdlet that directly communicates with the HPE OneView REST API.

<a href="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/library_interaction_diagram.png" target="_blank">
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/library_interaction_diagram.png" alt="" width="615" height="470" /></a>

### How to install the library
The library can be installed in one of two ways:

* Any release, go to the Code then <a href="https://github.com/HewlettPackard/POSH-HPOneView/releases" target="_blank">Releases</a> tab in this repository, and download the current release for the version you wish to download.
* Starting with the HPE OneView 3.10 library release, it is now published on the PowerShellGallery.  `Install-Module HPOneView.[310|400]` or `Save-Module HPOneView.[310|4.00]` can be used for those using PowerShell 4.0 (with the <a href="https://github.com/powerShell/powershellget" target="_blank">PowerShellGet module</a>) or newer

### Silent installation of library (for 2.00 only)
The installer technology used is provided from InnoSetup.  Included within the `2.00.604.0` release (older installers do not support full silent installation, as the installer will default to `JustMe`), a new directory called Unattended with sample INF files are provided.  The only custom key option supported within the Unattended INF answer file is `Users`.

**Table 4. Supported `Users` Key value in Unattended INF Answer File**

Value | Definition | Installation Directory
---------------------|-----|----
0 | Install to `JustMe` |  `%UserProfile%\Documents\WindowsPowerShell\Modules`
1 | Install to `AllUsers` |  `%WinDir%\System32\WindowsPowerShell\v1\Modules`

To execute a silent installation, use the following command line parameters:

`HPOneView PowerShell Library.exe /loadinf="{Unattend_File}.inf" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`

## Updated Installation directory for 3.00 and newer library
Starting with the HPE OneView 3.00 library, the installation directory will no longer reside in either the Windows (`$env:WinDir\System32\WindowsPowerShell\v1.0\Modules`) or Users (`$env:UserProfile\Documents\WindowsPowerShell\Modules`) directory.  Instead, the 3.00 library will now install to` $env:ProgramFiles\WindowsPowerShell\Modules\HPOneView.{VERSION}`, which follows the new common location Windows Management Framework 4 introduced.

## How to start using the 1.20 or older library
The `Connect-HPOVMgmt` CMDLET will authenticate you to the requested appliance. From there, a variable `$ciMgmtSessionId` (Type `[PSCustomObject]`) is created in your PowerShell runtime environment that other CMDLETs will use.  This object contains a property called `sessionId` which contains the authenticated users REST API session token that the internal `RestClient` function uses to add the required `auth` HTTP header.

Once completed, you can either close out of your PowerShell console, or issue the `Disconnect-HPOVMgmt` CMDLET to terminate your session, and return you back to your PowerShell consoles prior state.

## How to start using the 2.00 or newer library
New in the HPE OneView 2.00 library is the ability to connect to multiple appliances, which allows the user to execute various CMDLETs without requiring to disconnect and reconnect to other appliances within your PowerShell session.  The `Connect-HPOVMgmt` CMDLET will authenticate you to the requested appliance. From there, a session object (Type `[HPOneView.Appliance.Connection]`) is created and added to a global variable `$ConnectedSessions` (Type `[System.Collections.ArrayList]`) in your PowerShell runtime environment that other CMDLETs will use.  Within the `[HPOneView.Appliance.Connection]` object contains a number of properties, of which the connected appliance `hostname` value provided by `Connect-HPOVMgmt` is stored, along with the `SessionID` of your user session.

For more information about multiple appliance connection support, please review `get-help about_Appliance_Connections` from your PowerShell console, or read the online wiki page for <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/about_Appliance_Connections" target="_blank">about_Appliance_Connections</a>.

Once completed, you can either close out of your PowerShell console, or issue the `Disconnect-HPOVMgmt` CMDLET to terminate your session, and return you back to your PowerShell consoles prior state.

***
<div align=right><a href="#Top">Top</a></div>

## Sample Scripts

**NOTE:** Starting with the HPE OneView 3.00 library, the installation directory (including where Samples are stored) are no longer in either the Windows or Users directory.  Instead, the 3.00 library is now within` $env:ProgramFiles\WindowsPowerShell\Modules\HPOneView.{VERSION}`.

To ease the use of the HPE OneView PowerShell library, we have included a number of sample scripts administrators can use to quickly get familiar with the capabilities of the library.  The sample scripts are part of the Source Code and installer.  Depending on which installation selection you chose (Just You, or For Everyone), there is a Samples directory that contain all of the sample scripts.  By no means are they exhaustive, but will help you get more familiar with the library.

Sample Scripts location for **All Users** installation (Click on image for larger view):
<a href="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/HPOneView_POSH_All_Users_Samples.png" target="_blank">
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/HPOneView_POSH_All_Users_Samples.png" alt="" width="615" height="470" /></a>

Sample Scripts location for **Just Me** installation (Click on image for larger view):
<a href="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/HPOneView_POSH_Just_Me_Samples.png" target="_blank">
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/images/HPOneView_POSH_Just_Me_Samples.png" alt="" width="615" height="470" /></a>

Others have contributed example scripts to further automate management within the infrastructure.  Please use the following links to see other examples not included within the library Samples directory.

* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Rename-LANnetworks" target="_blank">Rename-LANNetwork</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-BladeSystemInventory" target="_blank">Get-BladeSystemInventory</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Import-Export-OVResources" target="_blank">Import/Export-OVResources</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Automate-Appliance-Backup" target="_blank"> Automate Appliance Backup</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Creator" target="_blank"> Create OV Resources</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/wiki/Creator-iLO" target="_blank"> Configure iLO settings from OneView</a>
* <a href="https://github.com/HewlettPackard/POSH-HPOneView/releases/tag/HPSIMtoOV" target="_blank"> HPSIM to HPE OneView Tool</a>

***
<div align=right><a href="#Top">Top</a></div>

## Additional Resources

#### HPE OneView Python Library
* <a href="https://github.com/HewlettPackard/python-hpOneView" target="_blank">HPE OneView Python library source code, updates and issues tracker</a>

#### HPE OneView Documentation on the HPE Enterprise Information Library
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Release Notes</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Support Matrix</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Installation Guide</a> 
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView User Guide</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Online Help</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView REST API Reference</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Firmware Management White Paper</a>
* <a href="http://hpe.com/info/OneView/docs" target="_blank">HPE OneView Deployment and Management White Paper</a>

#### HPE Virtual Connect Documentation
* <a href="http://hpe.com/info/VirtualConnect" target="_blank">Virtual Connect Command Line User Guide</a>
* <a href="http://hpe.com/info/VirtualConnect" target="_blank">Virtual Connect Enterprise Manager User Guide</a>
* <a href="http://hpe.com/info/VirtualConnect" target="_blank">Virtual Connect Enterprise Manager Command Line User Guide</a>

#### HPE OneView Community
* <a href="http://hpe.com/info/oneviewcommunity" target="_blank">HPE OneView Community Forums</a>

Learn more about HPE OneView at <a href="http://hpe.com/info/HPOneView" target="_blank">hpe.com/info/HPOneView</a>
***
<div align=right><a href="#Top">Top</a></div>