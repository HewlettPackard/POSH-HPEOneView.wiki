<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVLicense
<p>
Gets the installed licenses on the appliance.

### SYNTAX
<p>
<pre><code>Get-HPOVLicense [-Type] &lt;String&gt; [-State] &lt;String&gt;[ [-Summary] &lt;SwitchParameter&gt;][ [-Report] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
Generate a report of installed or required licenses, their type and assigned Nodes.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Summary &lt;SwitchParameter&gt;<p>
Display a condensed summary view of the installed or required licenses.  This does not return a License object that can be used with Remove-HPOVLicense.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.License**_
 
HPE OneView License



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVLicense
Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 16
ConsumedCapacity  : 16
TotalCapacity     : 32
UnlicensedCount   : 0

Product           : HP OneView Advanced w/o iLO
AvailableCapacity : 9
ConsumedCapacity  : 7
TotalCapacity     : 16
UnlicensedCount   : 0

</pre>
Retrieve all installed license objects on the connected appliance(s).


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVLicense -report
License Name        Available Total Associated Nodes
------------        --------- ----- ----------------
HPE OneView Advanced       242   256               14



Device        License Type Applied Date
------        ------------ ------------
Encl1, bay 1  Permanent    12/8/2014 
Encl1, bay 11 Permanent    12/8/2014 
Encl1, bay 12 Permanent    12/8/2014
Encl1, bay 13 Permanent    12/8/2014
Encl1, bay 14 Permanent    12/8/2014 
Encl1, bay 15 Permanent    12/8/2014 
Encl1, bay 16 Permanent    12/8/2014 
Encl1, bay 2  Permanent    12/8/2014 
Encl1, bay 3  Permanent    12/8/2014 
Encl1, bay 4  Permanent    12/8/2014
Encl1, bay 5  Permanent    12/8/2014 
Encl1, bay 6  Permanent    12/8/2014 
Encl1, bay 7  Permanent    12/8/2014 
Encl1, bay 8  Permanent    12/8/2014 

</pre>
Generate a report of licensed resources.



### Related Links

* [New-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)
* [Remove-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVLicense
<p>
Gets the installed licenses on the appliance.

### SYNTAX
<p>
<pre><code>Get-HPOVLicense [-Type] &lt;String&gt; [-State] &lt;String&gt;[ [-Summary] &lt;SwitchParameter&gt;][ [-Report] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
Generate a report of installed or required licenses, their type and assigned Nodes.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Summary &lt;SwitchParameter&gt;<p>
Display a condensed summary view of the installed or required licenses.  This does not return a License object that can be used with Remove-HPOVLicense.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.License**_
 
HPE OneView License



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVLicense
Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 16
ConsumedCapacity  : 16
TotalCapacity     : 32
UnlicensedCount   : 0

Product           : HP OneView Advanced w/o iLO
AvailableCapacity : 9
ConsumedCapacity  : 7
TotalCapacity     : 16
UnlicensedCount   : 0

</pre>
Retrieve all installed license objects on the connected appliance(s).


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVLicense -report
License Name        Available Total Associated Nodes
------------        --------- ----- ----------------
HPE OneView Advanced       242   256               14



Device        License Type Applied Date
------        ------------ ------------
Encl1, bay 1  Permanent    12/8/2014 
Encl1, bay 11 Permanent    12/8/2014 
Encl1, bay 12 Permanent    12/8/2014
Encl1, bay 13 Permanent    12/8/2014
Encl1, bay 14 Permanent    12/8/2014 
Encl1, bay 15 Permanent    12/8/2014 
Encl1, bay 16 Permanent    12/8/2014 
Encl1, bay 2  Permanent    12/8/2014 
Encl1, bay 3  Permanent    12/8/2014 
Encl1, bay 4  Permanent    12/8/2014
Encl1, bay 5  Permanent    12/8/2014 
Encl1, bay 6  Permanent    12/8/2014 
Encl1, bay 7  Permanent    12/8/2014 
Encl1, bay 8  Permanent    12/8/2014 

</pre>
Generate a report of licensed resources.



### Related Links

* [New-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)
* [Remove-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVLicense
<p>
Gets the installed licenses on the appliance.

### SYNTAX
<p>
<pre><code>Get-HPOVLicense [-Type] &lt;String&gt; [-State] &lt;String&gt;[ [-Summary] &lt;SwitchParameter&gt;][ [-Report] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Report &lt;SwitchParameter&gt;<p>
Generate a report of installed or required licenses, their type and assigned Nodes.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Summary &lt;SwitchParameter&gt;<p>
Display a condensed summary view of the installed or required licenses.  This does not return a License object that can be used with Remove-HPOVLicense.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;String&gt;<p>
Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO".

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.License**_
 
HPE OneView License



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVLicense
Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 1
ConsumedCapacity  : 0
TotalCapacity     : 1
UnlicensedCount   : 0

Product           : HP OneView Advanced
AvailableCapacity : 16
ConsumedCapacity  : 16
TotalCapacity     : 32
UnlicensedCount   : 0

Product           : HP OneView Advanced w/o iLO
AvailableCapacity : 9
ConsumedCapacity  : 7
TotalCapacity     : 16
UnlicensedCount   : 0

</pre>
Retrieve all installed license objects on the connected appliance(s).


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVLicense -report
License Name        Available Total Associated Nodes
------------        --------- ----- ----------------
HPE OneView Advanced       242   256               14



Device        License Type Applied Date
------        ------------ ------------
Encl1, bay 1  Permanent    12/8/2014 
Encl1, bay 11 Permanent    12/8/2014 
Encl1, bay 12 Permanent    12/8/2014
Encl1, bay 13 Permanent    12/8/2014
Encl1, bay 14 Permanent    12/8/2014 
Encl1, bay 15 Permanent    12/8/2014 
Encl1, bay 16 Permanent    12/8/2014 
Encl1, bay 2  Permanent    12/8/2014 
Encl1, bay 3  Permanent    12/8/2014 
Encl1, bay 4  Permanent    12/8/2014
Encl1, bay 5  Permanent    12/8/2014 
Encl1, bay 6  Permanent    12/8/2014 
Encl1, bay 7  Permanent    12/8/2014 
Encl1, bay 8  Permanent    12/8/2014 

</pre>
Generate a report of licensed resources.



### Related Links

* [New-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)
* [Remove-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVLicense
<p>
Gets the installed licenses on the appliance.

### SYNTAX
<p>
<pre><code>Get-HPOVLicense[ [-Type] &lt;Type&gt;][ [-State] &lt;State&gt;][ [-Summary] &lt;Summary&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.


### Parameters

-Type &lt;Type&gt;<p>
Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO".

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -State &lt;State&gt;<p>
Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent".

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -Summary &lt;Summary&gt;<p>
Generate Summary Report.  If omitted, a detailed report will be generated

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.License**_
 
HP OneView License



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVLicense
</pre>
Get installed licenses.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVLicense -summary
License Name         Available        Consumed        Total   Unlicensed
------------         ---------        --------        -----   ----------
HP OneView Advanced         16              16           32            0

</pre>
Get a summary report of licenses


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Get-HPOVLicense -report
License Name        Available Total Associated Nodes
------------        --------- ----- ----------------
HP OneView Advanced       242   256               14



Device        License Type Applied Date
------        ------------ ------------
Encl1, bay 1  Permanent    12/8/2014 
Encl1, bay 11 Permanent    12/8/2014 
Encl1, bay 12 Permanent    12/8/2014
Encl1, bay 13 Permanent    12/8/2014
Encl1, bay 14 Permanent    12/8/2014 
Encl1, bay 15 Permanent    12/8/2014 
Encl1, bay 16 Permanent    12/8/2014 
Encl1, bay 2  Permanent    12/8/2014 
Encl1, bay 3  Permanent    12/8/2014 
Encl1, bay 4  Permanent    12/8/2014
Encl1, bay 5  Permanent    12/8/2014 
Encl1, bay 6  Permanent    12/8/2014 
Encl1, bay 7  Permanent    12/8/2014 
Encl1, bay 8  Permanent    12/8/2014 

</pre>
Generate a report of licensed resources.



### Related Links

* [New-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)
* [Remove-HPOVLicense](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


***
<div align=right><a href="#Top">Top</a></div>
