<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## Update-HPOVLogicalEnclosureFirmware
<p>
Initiate Logical Enclosure Firmware update.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
You can update firmware from a logical enclosure for shared infrastructure, shared infrastructure and profiles, and OA (Onboard Administrators) only, if any.  When you update the firmware for an enclosure associated with a logical enclosure, the firmware baseline configured for the logical enclosure sets the baseline on the enclosure and each of the logical interconnects in the enclosure, as well as the OA.
 Firmware is updated in the following order: 

	* Onboard Administrators
	* Logical interconnects
	* Server hardware and their associated server profiles
 The Orchestrated activation option allows nondisruptive updates of interconnects in a production ready, properly configured, and redundant environment. Orchestrated firmware updates do not affect the network traffic and no outages are caused while the update process is in progress as one virtual connect module is always forwarding network traffic, with no or minimal impact to application network connection.
 A default delay of 8 minutes is set between activating or rebooting interconnect modules.
 Hypervisor clusters are updated nondisruptively when the orchestrated activation option is chosen. If the logical enclosure contains one or more hypervisor profiles, each hypervisor is serially placed into a maintenance mode before updating. It can take up to 90 minutes to place a hypervisor into the maintenance mode, perform the firmware update, and take it back out of the maintenance mode.
 Parallel activation activates all the interconnect modules at the same time, resulting in disruption of the network and storage connectivity. It is recommended to perform parallel activation during a maintenance window when you can better coordinate the downtime.
 When selecting "SharedInfrastructureAndServerProfiles" firmware update process, any servers without profiles will perform an automated offline firmware update. Assigned Server Profiles will require HPE Smart Update Tools (HPSUT, iSUT) to be installed and available.
 Required Privileges: Infrastructure administrator or Server administrator


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links



***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.20"></a>

### <u>HPE OneView 4.20 Library</u>

## Update-HPOVLogicalEnclosureFirmware
<p>
Initiate Logical Enclosure Firmware update.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
You can update firmware from a logical enclosure for shared infrastructure, shared infrastructure and profiles, and OA (Onboard Administrators) only, if any.  When you update the firmware for an enclosure associated with a logical enclosure, the firmware baseline configured for the logical enclosure sets the baseline on the enclosure and each of the logical interconnects in the enclosure, as well as the OA.
 Firmware is updated in the following order: 

	* Onboard Administrators
	* Logical interconnects
	* Server hardware and their associated server profiles
 The Orchestrated activation option allows nondisruptive updates of interconnects in a production ready, properly configured, and redundant environment. Orchestrated firmware updates do not affect the network traffic and no outages are caused while the update process is in progress as one virtual connect module is always forwarding network traffic, with no or minimal impact to application network connection.
 A default delay of 8 minutes is set between activating or rebooting interconnect modules.
 Hypervisor clusters are updated nondisruptively when the orchestrated activation option is chosen. If the logical enclosure contains one or more hypervisor profiles, each hypervisor is serially placed into a maintenance mode before updating. It can take up to 90 minutes to place a hypervisor into the maintenance mode, perform the firmware update, and take it back out of the maintenance mode.
 Parallel activation activates all the interconnect modules at the same time, resulting in disruption of the network and storage connectivity. It is recommended to perform parallel activation during a maintenance window when you can better coordinate the downtime.
 When selecting "SharedInfrastructureAndServerProfiles" firmware update process, any servers without profiles will perform an automated offline firmware update. Assigned Server Profiles will require HPE Smart Update Tools (HPSUT, iSUT) to be installed and available.
 Required Privileges: Infrastructure administrator or Server administrator


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links



***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Update-HPOVLogicalEnclosureFirmware
<p>
Initiate Logical Enclosure Firmware update.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
You can update firmware from a logical enclosure for shared infrastructure, shared infrastructure and profiles, and OA (Onboard Administrators) only, if any.  When you update the firmware for an enclosure associated with a logical enclosure, the firmware baseline configured for the logical enclosure sets the baseline on the enclosure and each of the logical interconnects in the enclosure, as well as the OA.
 Firmware is updated in the following order: 

	* Onboard Administrators
	* Logical interconnects
	* Server hardware and their associated server profiles
 The Orchestrated activation option allows nondisruptive updates of interconnects in a production ready, properly configured, and redundant environment. Orchestrated firmware updates do not affect the network traffic and no outages are caused while the update process is in progress as one virtual connect module is always forwarding network traffic, with no or minimal impact to application network connection.
 A default delay of 8 minutes is set between activating or rebooting interconnect modules.
 Hypervisor clusters are updated nondisruptively when the orchestrated activation option is chosen. If the logical enclosure contains one or more hypervisor profiles, each hypervisor is serially placed into a maintenance mode before updating. It can take up to 90 minutes to place a hypervisor into the maintenance mode, perform the firmware update, and take it back out of the maintenance mode.
 Parallel activation activates all the interconnect modules at the same time, resulting in disruption of the network and storage connectivity. It is recommended to perform parallel activation during a maintenance window when you can better coordinate the downtime.
 When selecting "SharedInfrastructureAndServerProfiles" firmware update process, any servers without profiles will perform an automated offline firmware update. Assigned Server Profiles will require HPE Smart Update Tools (HPSUT, iSUT) to be installed and available.
 Required Privileges: Infrastructure administrator or Server administrator


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links



***
<div align=right><a href="#Top">Top</a></div>
