<a name="top"></a>
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="5.00"></a>

### <u>HPE OneView 5.00 Library</u>

## Convert-HPOVServerProfileTemplate
<p>
Migrate Server Profile Template.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Use this Cmdlet to change the Server Hardware Type and/or Enclosure Group set within the Server Profile Template.  Changing to a different server hardware type may change the capabilities available to the server profile. Changing the enclosure group may change the connections which are available for the profile.

	* The server hardware field will be set to "unassigned", requiring re-seletion of server hardware.
	* It may also cause incompatibilities with the current configuration.
	* All deployed connections will have their port assignment set to "Auto".
	* Any incompatibilities will be flagged when the server profile is committed.
	* If the new server hardware type does not support the local storage configuration, some storage may be lost.
	* If the enclosure group is changed, mezzanine storage for HPE Synergy is lost and the disk drives are released.
	* To prevent data loss, cancel this operation and backup data before applying the profile.
	* Any change in the server hardware type will lead to the associated volume loss.

Required Permissions: Infrastructure administrator or Server administrator.


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links

* [ConvertTo-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVServerProfileTemplate)
* [Get-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileTemplate)
* [New-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate)
* [Remove-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfileTemplate)
* [Save-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfileTemplate)
* [Set-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerProfileTemplate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.20"></a>

### <u>HPE OneView 4.20 Library</u>

## Convert-HPOVServerProfileTemplate
<p>
Migrate Server Profile Template.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Use this Cmdlet to change the Server Hardware Type and/or Enclosure Group set within the Server Profile Template.  Changing to a different server hardware type may change the capabilities available to the server profile. Changing the enclosure group may change the connections which are available for the profile.

	* The server hardware field will be set to "unassigned", requiring re-seletion of server hardware.
	* It may also cause incompatibilities with the current configuration.
	* All deployed connections will have their port assignment set to "Auto".
	* Any incompatibilities will be flagged when the server profile is committed.
	* If the new server hardware type does not support the local storage configuration, some storage may be lost.
	* If the enclosure group is changed, mezzanine storage for HPE Synergy is lost and the disk drives are released.
	* To prevent data loss, cancel this operation and backup data before applying the profile.
	* Any change in the server hardware type will lead to the associated volume loss.

Required Permissions: Infrastructure administrator or Server administrator.


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links

* [ConvertTo-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVServerProfileTemplate)
* [Get-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileTemplate)
* [New-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate)
* [Remove-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfileTemplate)
* [Save-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfileTemplate)
* [Set-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerProfileTemplate)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Convert-HPOVServerProfileTemplate
<p>
Migrate Server Profile Template.

### SYNTAX
<p>
System.Collections.ArrayList
### Detailed Description
<p>
Use this Cmdlet to change the Server Hardware Type and/or Enclosure Group set within the Server Profile Template.  Changing to a different server hardware type may change the capabilities available to the server profile. Changing the enclosure group may change the connections which are available for the profile.

	* The server hardware field will be set to "unassigned", requiring re-seletion of server hardware.
	* It may also cause incompatibilities with the current configuration.
	* All deployed connections will have their port assignment set to "Auto".
	* Any incompatibilities will be flagged when the server profile is committed.
	* If the new server hardware type does not support the local storage configuration, some storage may be lost.
	* If the enclosure group is changed, mezzanine storage for HPE Synergy is lost and the disk drives are released.
	* To prevent data loss, cancel this operation and backup data before applying the profile.
	* Any change in the server hardware type will lead to the associated volume loss.

Required Permissions: Infrastructure administrator or Server administrator.


### Parameters

System.Collections.ArrayList

### Input Types

System.Collections.ArrayList

### Return Values

System.Collections.ArrayList

### Examples

System.Collections.ArrayList
### Related Links

* [ConvertTo-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/ConvertTo-HPOVServerProfileTemplate)
* [Get-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileTemplate)
* [New-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfileTemplate)
* [Remove-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServerProfileTemplate)
* [Save-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Save-HPOVServerProfileTemplate)
* [Set-HPOVServerProfileTemplate](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerProfileTemplate)


***
<div align=right><a href="#Top">Top</a></div>
