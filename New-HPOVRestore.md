<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## New-HPOVRestore
<p>
Upload appliance backup file to restore its configuration.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Using this cmdlet will initiate a restore of the appliance to the backup file specified.  Starts a restore operation from the backup file already uploaded to the appliance. Only one restore operation can run at a time. There is no way to cancel a restore once it has been started. The restore operation is destructive. Any configuration changes not included in the backup file will be lost. The appliance will raise alerts for any inconsistencies detected after the restore. If an unrecoverable error is detected during the restore, then the appliance will be set to the factory reset mode.

Restoring from a backup is a disruptive action:

	* The appliance restarts and users cannot log in to the appliance during the restore process. All users are
  logged out and their work is lost.
	* To prevent duplicate identifiers on the network, server hardware configurations are cleared if an associated
  server profile is not in the backup.
	* Server profiles that have been modified since the backup was taken are flagged with this message: "Server
  profile settings conflict with the server hardware configuration". To reapply the server profile
  configuration and restore network connectivity, you must unassign all flagged server profiles and then
  individually reassign the server profiles to the server hardware.
	* To prevent unintentional assignment of duplicate addresses or identifiers, all address and identifier ranges
  are disabled after the post-restore process completes. The appliance automatically re-creates replacement
  address and identifier ranges.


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

## New-HPOVRestore
<p>
Upload appliance backup file to restore its configuration.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Using this cmdlet will initiate a restore of the appliance to the backup file specified.  Starts a restore operation from the backup file already uploaded to the appliance. Only one restore operation can run at a time. There is no way to cancel a restore once it has been started. The restore operation is destructive. Any configuration changes not included in the backup file will be lost. The appliance will raise alerts for any inconsistencies detected after the restore. If an unrecoverable error is detected during the restore, then the appliance will be set to the factory reset mode.

Restoring from a backup is a disruptive action:

	* The appliance restarts and users cannot log in to the appliance during the restore process. All users are
  logged out and their work is lost.
	* To prevent duplicate identifiers on the network, server hardware configurations are cleared if an associated
  server profile is not in the backup.
	* Server profiles that have been modified since the backup was taken are flagged with this message: "Server
  profile settings conflict with the server hardware configuration". To reapply the server profile
  configuration and restore network connectivity, you must unassign all flagged server profiles and then
  individually reassign the server profiles to the server hardware.
	* To prevent unintentional assignment of duplicate addresses or identifiers, all address and identifier ranges
  are disabled after the post-restore process completes. The appliance automatically re-creates replacement
  address and identifier ranges.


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

## New-HPOVRestore
<p>
Upload appliance backup file to restore its configuration.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Using this cmdlet will initiate a restore of the appliance to the backup file specified.  Starts a restore operation from the backup file already uploaded to the appliance. Only one restore operation can run at a time. There is no way to cancel a restore once it has been started. The restore operation is destructive. Any configuration changes not included in the backup file will be lost. The appliance will raise alerts for any inconsistencies detected after the restore. If an unrecoverable error is detected during the restore, then the appliance will be set to the factory reset mode.

Restoring from a backup is a disruptive action:

	* The appliance restarts and users cannot log in to the appliance during the restore process. All users are
  logged out and their work is lost.
	* To prevent duplicate identifiers on the network, server hardware configurations are cleared if an associated
  server profile is not in the backup.
	* Server profiles that have been modified since the backup was taken are flagged with this message: "Server
  profile settings conflict with the server hardware configuration". To reapply the server profile
  configuration and restore network connectivity, you must unassign all flagged server profiles and then
  individually reassign the server profiles to the server hardware.
	* To prevent unintentional assignment of duplicate addresses or identifiers, all address and identifier ranges
  are disabled after the post-restore process completes. The appliance automatically re-creates replacement
  address and identifier ranges.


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
