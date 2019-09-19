<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## ConvertTo-HPOVImageStreamerConfiguration
<p>
Convert Logical Enclosure to support HPE Image Streamer.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Convert Logical Enclosure and associated Enclosure Group and Logical Interconnect Group to support Internal Image Streamer configuration.  HPE Synergy Virtual Connect Logical Interconnect Group must reside in Bays 3 and 6 in order to be reconfigured.

When using this Cmdlet, a service outage will ocurr, as the Logical Enclosure will need to be recreated.  This means Server Profiles will be unassigned, Logical Enclosure removed then recreated, and then Server Profiles reassigned to their original location.  If the Logical Enclousre contains HPE Synergy SAS Logical Interconnects, data loss may ocurr, as the Server Profiles may not be assigned in the right order, which would cause disk selection to assign different physical disks.  Please make sure all data is backed up prior to migration.  By Default, the Cmdlet will not migrate a Logical Enclosure if SAS Logical Interconnects are found.  To override, use the -IgnoreSasLogicalInterconnects switch, which again may cause loss of data.

Any associated Enclosure Groups with the Virtual Connect Ethernet Logical Interconnec Group will also be modified.  If this is not intended, you should first remove the Logical Interconnect Group from the Enclosure Group before executing this Cmdlet.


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

## ConvertTo-HPOVImageStreamerConfiguration
<p>
Convert Logical Enclosure to support HPE Image Streamer.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Convert Logical Enclosure and associated Enclosure Group and Logical Interconnect Group to support Internal Image Streamer configuration.  HPE Synergy Virtual Connect Logical Interconnect Group must reside in Bays 3 and 6 in order to be reconfigured.

When using this Cmdlet, a service outage will ocurr, as the Logical Enclosure will need to be recreated.  This means Server Profiles will be unassigned, Logical Enclosure removed then recreated, and then Server Profiles reassigned to their original location.  If the Logical Enclousre contains HPE Synergy SAS Logical Interconnects, data loss may ocurr, as the Server Profiles may not be assigned in the right order, which would cause disk selection to assign different physical disks.  Please make sure all data is backed up prior to migration.  By Default, the Cmdlet will not migrate a Logical Enclosure if SAS Logical Interconnects are found.  To override, use the -IgnoreSasLogicalInterconnects switch, which again may cause loss of data.

Any associated Enclosure Groups with the Virtual Connect Ethernet Logical Interconnec Group will also be modified.  If this is not intended, you should first remove the Logical Interconnect Group from the Enclosure Group before executing this Cmdlet.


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

## ConvertTo-HPOVImageStreamerConfiguration
<p>
Convert Logical Enclosure to support HPE Image Streamer.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Convert Logical Enclosure and associated Enclosure Group and Logical Interconnect Group to support Internal Image Streamer configuration.  HPE Synergy Virtual Connect Logical Interconnect Group must reside in Bays 3 and 6 in order to be reconfigured.

When using this Cmdlet, a service outage will ocurr, as the Logical Enclosure will need to be recreated.  This means Server Profiles will be unassigned, Logical Enclosure removed then recreated, and then Server Profiles reassigned to their original location.  If the Logical Enclousre contains HPE Synergy SAS Logical Interconnects, data loss may ocurr, as the Server Profiles may not be assigned in the right order, which would cause disk selection to assign different physical disks.  Please make sure all data is backed up prior to migration.  By Default, the Cmdlet will not migrate a Logical Enclosure if SAS Logical Interconnects are found.  To override, use the -IgnoreSasLogicalInterconnects switch, which again may cause loss of data.

Any associated Enclosure Groups with the Virtual Connect Ethernet Logical Interconnec Group will also be modified.  If this is not intended, you should first remove the Logical Interconnect Group from the Enclosure Group before executing this Cmdlet.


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
