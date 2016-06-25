<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVAddressPool

#### SYNOPSIS

Retrieve Address Pool information.

#### SYNTAX

<pre><code> Get-HPOVAddressPool [[-Type] &lt;Array&gt;] [[-Ranges] &lt;SwitchParameter&gt;] [[-Report] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will get the avilable and configured Address Pools, and their associated Ranges from the appliance.  Currently, the appliance supports the following Address Pools:
    
    * VMAC
    * VWWN
    * VSN
    
You can specify one, some or all of the Pool types.  A Range switch is provided to include the associated Range objects.  A report switch is provided to display a report of each Address Pool type.

#### PARAMETERS


`-Type [<Array>]`

	The Address Pool type.  Accepted values are VMAC, VWWN, VSN, or All. 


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
<td>all </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Ranges [<SwitchParameter>]`

	Include the associated Ranges within the response. 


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

	Generate a report view of all or specified Pools.  Can include the ranges within the pool. 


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
_**HPOneView.Appliance.AddressPool [System.Management.Automation.PSCustomObject]**_
 <p> Single Address Pool and its contents.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.AddressPool>**_
 <p> Collection of Address Pools and their contents.
 <p>
#### RELATED LINKS

* [New-HPOVAddressRange] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressRange)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAddressPool

</pre>
Get the address pools.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVAddressPool -ranges

</pre>
Get the address pools, and associated ranges.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVAddressPool -type vmac -ranges

</pre>
Get the vmac address pool, and associated ranges.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVAddressPool

#### SYNOPSIS

Retrieve Address Pool information.

#### SYNTAX

<pre><code> Get-HPOVAddressPool [[-Type] &lt;Array&gt;] [[-Ranges] &lt;SwitchParameter&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will get the avilable and configured Address Pools, and their associated Ranges from the appliance.  Currently, the appliance supports the following Address Pools:
    
    * VMAC
    * VWWN
    * VSN
    
You can specify one, some or all of the Pool types.  A Range switch is provided to include the associated Range objects.  A report switch is provided to display a report of each Address Pool type.

#### PARAMETERS


`-Type [<Array>]`

	The Address Pool type.  Accepted values are VMAC, VWWN, VSN, or All. 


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
<td>@("all") </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Ranges [<SwitchParameter>]`

	Include the associated Ranges within the response. 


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

	Generate a report view of all or specified Pools.  Can include the ranges within the pool. 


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
 <p> Collection of Address Pools and their contents.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Single Address Pool and its contents.
 <p>
#### RELATED LINKS

* [New-HPOVAddressRange] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressRange)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAddressPool

</pre>
Get the address pools.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVAddressPool -ranges

</pre>
Get the address pools, and associated ranges.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVAddressPool -type vmac -ranges

</pre>
Get the vmac address pool, and associated ranges.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVAddressPool

#### SYNOPSIS

Retrieve Address Pool information.

#### SYNTAX

<pre><code> Get-HPOVAddressPool [[-Type] &lt;Array&gt;] [[-Ranges] &lt;SwitchParameter&gt;] [[-Report] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will get the avilable and configured Address Pools, and their associated Ranges from the appliance.  Currently, the appliance supports the following Address Pools:
    
* VMAC
* VWWN
* VSN
    
You can specify one, some or all of the Pool types.  A Range switch is provided to include the associated Range objects.  A report switch is provided to display a report of each Address Pool type.

#### PARAMETERS


`-Type [<Array>]`

	The Address Pool type.  Accepted values are VMAC, VWWN, VSN, or All. 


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
<td>@("all") </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Ranges [<SwitchParameter>]`

	Include the associated Ranges within the response. 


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

	Generate a report view of all or specified Pools.  Can include the ranges within the pool. 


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
 <p> Collection of Address Pools and their contents.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Single Address Pool and its contents.
 <p>
#### RELATED LINKS

* [New-HPOVAddressRange] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressRange)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAddressPool

</pre>
Get the address pools.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVAddressPool -ranges

</pre>
Get the address pools, and associated ranges.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVAddressPool -type vmac -ranges

</pre>
Get the vmac address pool, and associated ranges.

            
            

***
<div align=right><a href="#Top">Top</a></div>


