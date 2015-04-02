##Overview

###Export-OVResources
Export-OVResources.ps1 is a PowerShell script that exports the following OV resources to CSV files:

* Ethernet networks
* FibreChannel networks
* Logical Interconnect Group
* Uplinks
* Enclosure Group
* Enclosure
* Profile Connections
* Server Profile

Each resource is exported to a separate csv file.

####Import-OVResources

Import-OVResources.ps1 is a PowerShell script that imports the following OV resources from CSV files

* Ethernet networks
* FibreChannel networks
* Logical Interconnect Group
* Uplinks
* Enclosure Group
* Enclosure
* Profile Connections
* Server Profile

The CSV files are created from the Export-OVresources script. If you create your own CSV files, ensure that they have the same header definitions as created by the Export function.

###Use cases for the Import and Export functions

* You want to replicate configured resources from an HP OneView production environment to POC/Lab for troubleshooting.
* You want to do parallel upgrade instead of in-place upgrade of OneView. You keep your existing environment running and build a new one with the same config.
* You distribute management of your environment through multiple instances of OneView and want to have a single configuration across all instances.
* You want to create a report/documentation of your environment.
* Finally, you want to learn PowerShell.  Using the POSH library is a good case study and you do not have the courage to learn REST API's. :=)

##Pre-requisites</h1>

* HP OneView appliance v1.20 or above
* Enclosure managed by OneView
* PowerSHell v3.0
* [HP OneView PowerShell 1.20 Library] (https://github.com/HewlettPackard/POSH-HPOneView/releases)

###Syntax

Use the help provided in the script to have detailed description of the syntax. The basic syntax is:

<pre>.\Export-OVresources.ps1  OVApplianceIP &lt;IP-Address&gt;
-OVAdminName &lt;some_user&gt; -OVAdminPassword &lt;this_password&gt;
-OneViewModule HPOneView.120 [CSV_Type_Parameter] [path]\{filename}.csv</pre>

<pre>.\Import-OVresources.ps1  OVApplianceIP &lt;IP-Address&gt;
-OVAdminName &lt;some_user&gt; -OVAdminPassword &lt;this_password&gt;
-OneViewModule HPOneView.120 [CSV_Type_Parameter] [path]\{filename}.csv</pre>

###Scripts in Action

#####Export OV resources

Server Profiles

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image002.jpg" border=0 height=498 />

 Profile Connection(s)
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image003.jpg" border=0 height=573 />

Enclosure(s)

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image004.jpg" border=0 height=152 />

Enclosure group(s)

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image005.jpg" border=0 height=156 />

Uplink Sets

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image006.jpg" border=0 height=342 />

FC Network(s)

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image007.jpg" border=0 height=192 />

Ethernet Network(s)

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Import-Export-OVResources_files/HowTo-Import-Export-OVResources_files/image008.jpg" border=0 height=534 />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/icon_download.png"/>[Download Script Source] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Examples/Import-Export-OVResources.zip)