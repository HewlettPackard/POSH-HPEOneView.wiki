# Before you begin

## OneView health monitoring for legacy servers

Network management systems use SNMP (Simple Network Management Protocol)
to monitor network-attached devices. The appliance uses SNMP to retrieve
information from managed devices. The devices use SNMP to send
asynchronous notifications (called traps) to the appliance.

You specify a read community string that serves as a credential to
verify access to the SNMP data on the managed devices. The HP OneView
appliance sends the read community string to enclosures (through their
OAs) and to the servers (though their iLO management processors). Some
older devices require manual host OS configuration.

### SNMP OS host agents for HP ProLiant servers

For the HP OneView appliance to monitor the health of HP ProLiant G6 and
HP ProLiant G7 servers, you need to update the SNMP settings for the
server and iLO3 prior to or after the migration.

1.  Configure SNMP on the host to use the community string and trap
    destination of the HP OneView appliance.

2.  Using the latest SPP, install the HP management agent set and
    associated drivers. You will be prompted for the SNMP community
    string and the trap destination.

3.  After the HP management agent set and associated drivers are
    installed and running, add the HP ProLiant G6 and HP ProLiant G7
    server blade to the appliance.

If you install the agents and drivers after adding the G6 or G7 server,
you might have to refresh the G7 server blade from the Server Hardware
screen.
___
<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image004.gif" border=0 />  **NOTE:** If you change the appliance read community string, you must reconfigure all HP ProLiant G6 and HP ProLiant G7 server SNMP OS host agents to use the new read community string. The appliance cannot propagate this update to the host OS.
___
                      

# SIMtoOV.ps1 PowerShell Script

## Overview

SIMtoOV.ps1 is a PowerShell script that retrieves managed nodes from an
HP Systems Insight Manager CMS and adds them to and HP OneView appliance
for monitoring. Using a GUI wizard-like interface, the user is first
prompted to select nodes from an available list that he or she wishes to
add to OneView. The user is then prompted to provide credentials for the
nodes. Credentials can be suppled individually or provided for a group
of nodes containing common credentials by multi-selecting the nodes. For
full help and examples on executing SIMtoOV.ps1, run the command
“get-help .\\SIMtoOV.ps1 –full” from a PowerShell command window.

Accompanying Resources and Prerequisites
----------------------------------------

SIMtoOV utilizes the [HP OneView PowerShell
Library](https://github.com/HewlettPackard/POSH-HPOneView) that is
hosted on GitHub. The following list of prerequisites are required for
using the SIMtoOV script and the HP OneView PowerShell Library.

-   [Windows Management Framework
    3.0](http://www.microsoft.com/en-us/download/details.aspx?id=34595)

-   [Windows Management Framework
    4.0](http://www.microsoft.com/en-us/download/details.aspx?id=40855)

-   [.Net Framework
    4.0](http://www.microsoft.com/en-us/download/details.aspx?id=17851)

Usage: Executing the Script
---------------------------

### Execution requirements

SIMtoOV must be executed from the HP SIM Central Management Server (CMS)
as a user with full administrative privileges to HP SIM.

### SIMtoOV.ps1 Help

PS D:\\HP Work\\Fusion\\Scripts&gt; get-help simtoov.ps1 -full

NAME

D:\\HP Work\\Fusion\\Scripts\\SIMtoOV.ps1

SYNOPSIS

Retrieves nodes from an HP SIM database for potential migration to HP
OneView

SYNTAX

D:\\HP Work\\Fusion\\Scripts\\SIMtoOV.ps1 \[\[-removeFromSim\]\]
\[-logDir &lt;String&gt;\] \[-WhatIf\] \[-Confirm\]
\[&lt;CommonParameters&gt;\]

DESCRIPTION

SIMtoOV.ps1 queries an HP SIM database for nodes that can be migrated to
HP OneView for monitoring. It retrieves supported C7000 enclosures and
DL servers. The GUI allows the user to select the nodes and input
credentials for nodes or node groups.

PARAMETERS

-removeFromSim \[&lt;SwitchParameter&gt;\]

This switch parameter will cause the script to attempt to remove the
node(s) from the HP SIM database after importing to OneView.

|  |  |
| ----- | ----- |
| Required? | false |
| Position? | 1 |
| Default value | False |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

-logDir &lt;String&gt;

This string parameter specifies where to save the log file SIMtoOV.log.

|  |  |
| ----- | ----- |
| Required? | false |
| Position? | named |
| Default value |  |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

-WhatIf \[&lt;SwitchParameter&gt;\]

|  |  |
| ----- | ----- |
| Required? | false |
| Position? | named |
| Default value | False |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

-Confirm \[&lt;SwitchParameter&gt;\]

|  |  |
| ----- | ----- |
| Required? | false |
| Position? | named |
| Default value | False |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about\_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

INPUTS

None

OUTPUTS

None

NOTES

This script requires PowerShell 3.0, and the PowerShell library for OneView 1.20 or greater.

https://www.microsoft.com/en-us/download/details.aspx?id=34595

https://github.com/HewlettPackard/POSH-HPOneView

-------------------------- EXAMPLE 1 --------------------------
```PowerShell
PS C:&gt;.\\SIMtoOV.ps1
```
Executes the script, leaves the nodes in the SIM database, and logs to
the script directory.

-------------------------- EXAMPLE 2 --------------------------
```PowerShell
PS C:&gt;.\\SIMtoOV.ps1 -removeFromSim
```
Executes the script, removes the nodes in the SIM database, and logs to
the script directory.

-------------------------- EXAMPLE 3 --------------------------
```PowerShell
PS C:&gt;.\\SIMtoOV.ps1 -removeFromSim -logDir c:\\logs
```
Executes the script, removes the nodes in the SIM database, and logs to
the c:\\logs directory

Usage: GUI Navigation
---------------------

### 

### Step 1: Selecting available nodes

**Figure 1.** Available Nodes

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image005.png" width=400 border=0 />


Figure 1 provides an example of the first screen presented in the
wizard-like interface. From here the user can utilize the CTRL and SHIFT
keys for multi-select functionality in choosing which of the available
nodes to attempt to add to HP OneView.

**Figure 2.** Selecting Nodes

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image006.png" width=400 border=0 />

Figure 2 shows the selected nodes highlighted in blue. The user can use
the single arrow buttons to move the nodes from the available list
(left) to the selected list (right) and vice versa. Using the double
arrow buttons will move all nodes to the selected list.

**Figure 3.** Selected nodes

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image007.png" width=400 border=0 />

Figure 3 shows the selected nodes in the left list box. Once all desired
nodes have been selected, choose “OK” to continue entering credentials
for the selected nodes.

### Step 2: Entering node credentials

### 

**Figure 4.** Select nodes with common credentials

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image008.png" width=400 border=0 />

### 

Figure 4 shows the selection of two nodes. These nodes have common
access credentials. The user selects all nodes with common credentials
and then chooses the “Edit” button to enter the credentials for the
selected nodes. The entered credentials will be applied to all nodes
that are selected.

**Figure 5.** Entering credentials

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image009.png" width=400 border=0 />

Figure 5 shows the credentials dialog box. The user inputs the common
credential for all nodes selected in the previous step. This step is
repeated for each set of nodes with common credentials.

### Step 3: Completing node configuration and beginning migration to OneView

**Figure 6.** Completing credential entry

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image010.png" width=400 border=0 />

Figure 6 shows the completion of credential entry for all nodes. Once
all nodes have credentials they will display in the right list box in
groupings of common credential and the “Done” button will be activated.
Once this step is complete the user is prompted to login to HP OneView

### Step 4: Connecting to the HP OneView appliance with the PowerShell library

**Figure 7.** Connecting to OneView

<img src="https://raw.githubusercontent.com/wiki/HewlettPackard/POSH-HPOneView/SimToOvImages/image011.png" width=400 border=0 />

Figure 7 shows the “Connect-HPOVMgmt” cmdlet from the HP OneVIew
PowerShell library. Once this connection is established the selected
nodes are added to OneView.

Limitations
-----------

The SIMtoOV PowerShell script is not designed to migrate nodes from HP
SIM for management. Nodes migrated using the utility will be for health
monitoring only within HP OneView.

SIMtoOV will not migrate any C7000 enclosures unless all servers in the
enclosure are supported for monitoring. For a list of supported servers
please the the [HP OneView 1.20 Support
Matrix](http://h20564.www2.hp.com/portal/site/hpsc/public/kb/docDisplay/?docId=c04508723)
at <http://www.hp.com/go/oneview/docs>.

SIMtoOV will not peform any SNMP configuration on legacy supported HP
Proliant servers.

### Important

SIMtoOV only supports adding nodes to HP OneView version 1.20 for
monitored purposes only