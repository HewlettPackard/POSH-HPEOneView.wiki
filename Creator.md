# Overview
Creator.ps1 is a PowerShell script used to create OV Resources using CSV files.
List of OV resources includes:
* Ethernet Networks - Network Sets
* Fiber Channel networks : Direct Attach or Fabric Attach
* SAN Manager
* Storage System / Storage Pools
* Storage Volume Templates / Storage Volumes
* Logical Interconnect Groups
* UpLink Sets
* Enclosure Groups
* Enclosures
* Server Profiles with network connections and attached storage

# Instructions
Download the Creator-Oneview.zip file and follow the instructions as documented in the **HPE OneView Automation with PowerShell** document

# Pre-requisites
* OneView appliance 1.2 / 2.0
* OneView DCS appliance 1.2 / 2.0
* OneView PowerShell library v1.20.275.0
* Windows PowerShell 3.0

# Examples of OV resources creation
     .\Creator.ps1 – OVApplianceIP 10.254.1.39 – OVAdminName Administrator –OVAdminPassword P@ssword1 – OneViewModule HPOneView.120 –OVEthernetnetworksCSV CSV\DCS-1-Ethernetnetworks.csv

