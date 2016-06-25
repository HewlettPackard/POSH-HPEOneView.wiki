<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVLicense

#### SYNOPSIS

Gets the installed licenses on the appliance.

#### SYNTAX

<pre><code> Get-HPOVLicense [[-Type] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Summary] &lt;SwitchParameter&gt;] [[-Report] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.

#### PARAMETERS


`-Type [<String>]`

	Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-State [<String>]`

	Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Summary [<SwitchParameter>]`

	Display a condensed summary view of the installed or required licenses.  This does not return a License object that can be used with Remove-HPOVLicense. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Report [<SwitchParameter>]`

	Generate a report of installed or required licenses, their type and assigned Nodes. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.License**_
 <p> HPE OneView License
 <p>
#### RELATED LINKS

* [New-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense) 
* [Remove-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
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
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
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

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVLicense

#### SYNOPSIS

Gets the installed licenses on the appliance.

#### SYNTAX

<pre><code> Get-HPOVLicense [[-Type] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Summary] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed and what licenses are consumed.

#### PARAMETERS


`-Type [<String>]`

	Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-State [<String>]`

	Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Summary [<SwitchParameter>]`

	Generate Summary Report.  If omitted, a detailed report will be generated 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.License**_
 <p> HP OneView License
 <p>
#### RELATED LINKS

* [New-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense) 
* [Remove-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVLicense

</pre>
Get installed licenses.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVLicense -summary
License Name         Available        Consumed        Total   Unlicensed
------------         ---------        --------        -----   ----------
HP OneView Advanced         16              16           32            0


</pre>
Get a summary report of licenses
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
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

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVLicense

#### SYNOPSIS

Gets the installed licenses on the appliance.

#### SYNTAX

<pre><code> Get-HPOVLicense [[-Type] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Summary] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed
and what licenses are consumed.

#### PARAMETERS


`-Type [<String>]`

	Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>1</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-State [<String>]`

	Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent". 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Summary [<SwitchParameter>]`

	Generate Summary Report.  If omitted, a detailed report will be generated 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>false</td></tr>
<tr>
<td>Position?</td>
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> HP OneView License report or summary.
 <p>
#### RELATED LINKS

* [New-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> get-HPOVlicense

</pre>
Get installed licenses.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> get-HPOVlicense -summary
Displaying Summary Report

License Name         Available        Consumed        Total   Unlicensed
------------         ---------        --------        -----   ----------
HP OneView                  16              16           32            0


</pre>
Get a summary report of licenses

            
            

***
<div align=right><a href="#Top">Top</a></div>


