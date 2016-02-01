# Overview
Creator.ps1 is a PowerShell script used to create OV Resources using CSV files.
List of OV resources includes:
* Ethernet Networks - Network Sets
* Fibre Channel networks : Direct Attach or Fabric Attach
* SAN Manager
* Storage System / Storage Pools
* Storage Volume Templates / Storage Volumes
* Logical Interconnect Groups
* UpLink Sets
* Enclosure Groups
* Enclosures
* Server Profiles with network connections and attached storage


# Pre-requisites
* OneView appliance 1.2 / 2.0
* OneView PowerShell library v1.20
* Windows PowerShell 3.0
* Microsoft Excel


# Instructions
* Download the Creator-Oneview.zip file.
* On your Windows machine, create a folder, for example C:\OneView
* Unzip Creator-Oneview.zip in the folder
* Open a PowerShell command window with the Administrator privilege.
* if necessary, run the command : Set-ExecutionPolicy Unrestricted
* Go to the folder C:\OneView\CSV
* Open the Excel file and review the different tabs.The Excel file contains all definitions for various attributes. Each attribute and possible values are contained in tabs in Excel


<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/Excel-file.png" />



* Modify values in each tab to match with your environment
* Save the Excel file.
* Generate corresponding CSV files using the script below: 

          C:\OneView\ExportExceltoCSV.ps1 -ExcelFile C:\OneView\OneViewNetwork-2016.xlsx 

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/ExporttoCSV.png" />




# Script in Action!

**Note 1:** Replace the default values with values defined in your appliance:
* IP address of the OV appliance
* Username and password of the OV administrator

**Note 2:**
* Each operation can be executed independently. If you don't want to create a given resource, you can simply skip the operation. However, there are some dependencies of resources and order of creation operation. For instance, you cannot create enclosure group before creating Logical Interconnect groups. A prefix is used in each CSV file to remind the sequence order.

### Create OneView Ethernet networks

     C:\OneView\Creator.ps1 -OVEthernetNetworksCSV c:\Oneview\csv\1-EthernetNetworks.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/Ether-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/Ether-2.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/Ether-3.png" />



### Import SAN Manager

     C:\OneView\Creator.ps1 -OVSanManagerCSV c:\Oneview\csv\2a-SANManager.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SAN-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SAN-2.png" />


### Import StorageSystem and Create Fibre Channel networks

     C:\OneView\Creator.ps1 -OVStorageSystemCSV c:\Oneview\csv\3a-StorageSystem.csv -OVFCNetworksCSV c:\Oneview\csv\3b-FCNetworks.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120


<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/fc-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/FC-2.png" />


<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-2.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-3.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-4.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-5.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sts-6.png" />




### Create Fibre Channel networks ONLY

     C:\OneView\Creator.ps1 -OVFCNetworksCSV c:\Oneview\csv\3b-FCNetworks.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/fc-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/FC-2.png" />


### Create Storage Volume Templates and Storage Volumes

	 C:\OneView\Creator.ps1 -OVStorageVolumeTemplateCSV c:\Oneview\csv\4a-StorageVolumeTemplate.csv  -OVStorageVolumeCSV c:\Oneview\csv\4b-StorageVolume.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPsveView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sv-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sv-2.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/sv-3.png" />



### Create Logical Interconnect Group
	 C:\OneView\Creator.ps1  -OVLogicalInterConnectGroupCSV c:\Oneview\csv\5-LogicalInterConnectGroup.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/lig-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/lig-2.png" />

### Create Uplink Sets
	 C:\OneView\Creator.ps1  -OVUplinkSetCSV c:\Oneview\csv\6-Uplinkset.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120


<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/ul-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/ul-2.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/ul-3.png" />



### Create Enclosure Groups
	 C:\OneView\Creator.ps1  -OVEnclosureGroupCSV c:\Oneview\csv\7-EnclosureGroup.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/EG-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/EG-2.png" />


### Create Enclosures
	 C:\OneView\Creator.ps1  -OVEnclosureCSV c:\Oneview\csv\8-Enclosure.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/enc-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/enc-2.png" />


### Create Server Profiles
	C:\OneView\Creator.ps1  -OVProfileCSV c:\Oneview\csv\9a-Profile.csv -OVProfileConnectionCSV c:\Oneview\csv\9b-ProfileConnection.csv -OVProfileStorageCSV c:\Oneview\csv\9c-ProfileStorage.csv -OVApplianceIP 10.254.1.39 -OVAdminName administrator -OVAdminPassword P@ssword1 -OneViewModule HPOneView.120

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SP-1.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SP-2.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SP-3.png" />

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/Creator_files/SP-4.png" />


<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/Examples/icon_download.png"/>[Download Script Source] 
(https://github.com/HewlettPackard/POSH-HPOneView/wiki/Examples/Creator.zip)
