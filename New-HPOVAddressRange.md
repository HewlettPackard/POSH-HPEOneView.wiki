<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVAddressRange

#### SYNOPSIS

Create an Address Range.

#### SYNTAX

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt; [-Start] &lt;String&gt; [-End] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will assist with creating a new Address Pool Range.  The support Address Pool Types are MAC Addresses (VMAC), Fibre Channel/FCoE World Wide Name (VWWN), and Server Serial Number (VSN).

When creating new Address Pool Ranges, the Generated Range Type will allocate 1,048,576 MAC or WWN addresses, whereas it will allocate 46,656 Serial Numbers.

If you specify a Custom Range Type, you must specify a range of addresses no smaller than 128, and no more than 1,048,576 per range.

Custom Address Ranges must adhere to the following format rules:

* The MAC Address must be IEEE Compliant, and the format must be XH:XX:XX:XX:XX:XX,
    where H must be 0, 2, 4, 6, 8, A, C or E.

    Example:  12:22:33:44:55:00

* The WWN Address must be IEEE compliant, and the format must be 10:00:XH:XX:XX:XX:XX:XX,
    where H must be 0, 2, 4, 6, 8, A, C or E.

    Example:  10:00:6C:9F:06:B0:00:00

* The Serial Number addresses must start with VCU, and cannot contain more than 10 characters total.

    Example:  VCU1234567

#### PARAMETERS


`-PoolType <String>`

	Specify the Pool Type the new Range will be assinged to.  Accepted values are: 

  
 * VMAC 
 * VWWN 
 * VSN 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-RangeType <String>`

	The type of Address Range to create.  Accepted values are: 

  
 * Generated 
 * Custom 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>Generated </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Start <String>`

	The starting address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-End <String>`

	The ending address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectSessions} 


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
<td>${Global:ConnectedSessions} </td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Newly created and assigned Address Pool Range resource object.
 <p>
#### RELATED LINKS

* [Get-HPOVAddressPool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:> New-HPOVAddressRange -PoolType vmac -RangeType Generated

</pre>
Create a new Appliance generated VMAC Pool Range.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:> New-HPOVAddressRange vwwn Custom 10:00:6C:9F:06:B0:00:00 10:00:6C:9F:06:BF:FF:FF -ApplianceConnection MyAppliance1.domain.com

</pre>
Create a new VWWN Address Pool Range with the custom addresses, for the MyAppliance1.domain.com appliance connection.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVAddressRange

#### SYNOPSIS

Create an Address Range.

#### SYNTAX

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt; [-Start] &lt;String&gt; [-End] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will assist with creating a new Address Pool Range.  The support Address Pool Types are MAC Addresses (VMAC), Fibre Channel/FCoE World Wide Name (VWWN), and Server Serial Number (VSN).

When creating new Address Pool Ranges, the Generated Range Type will allocate 1,048,576 MAC or WWN addresses, whereas it will allocate 46,656 Serial Numbers.

If you specify a Custom Range Type, you must specify a range of addresses no smaller than 128, and no more than 1,048,576 per range.

Custom Address Ranges must adhere to the following format rules:

    * The MAC Address must be IEEE Compliant, and the format must be XH:XX:XX:XX:XX:XX,
      where H must be 0, 2, 4, 6, 8, A, C or E.

      Example:  12:22:33:44:55:00

    * The WWN Address must be IEEE compliant, and the format must be 10:00:XH:XX:XX:XX:XX:XX,
      where H must be 0, 2, 4, 6, 8, A, C or E.

      Example:  10:00:6C:9F:06:B0:00:00

    * The Serial Number addresses must start with VCU, and cannot contain more than 10 characters total.

      Example:  VCU1234567

#### PARAMETERS


`-PoolType <String>`

	Specify the Pool Type the new Range will be assinged to.  Accepted values are: 

  
 * VMAC 
 * VWWN 
 * VSN 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-RangeType <String>`

	The type of Address Range to create.  Accepted values are: 

  
 * Generated 
 * Custom 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>Generated </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Start <String>`

	The starting address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-End <String>`

	The ending address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p>     Newly created and assigned Address Pool Range resource object.
 <p>
#### RELATED LINKS

* [Get-HPOVAddressPool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:> New-HPOVAddressRange -PoolType vmac -RangeType Generated

</pre>
Create a new Appliance generated VMAC Pool Range.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:> New-HPOVAddressRange vwwn Custom 10:00:6C:9F:06:B0:00:00 10:00:6C:9F:06:BF:FF:FF

</pre>
Create a new VWWN Address Pool Range with the custom addresses.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:> New-HPOVAddressRange vmac Custom 12:22:33:44:55:00 12:22:33:44:66:FF
type                 : Range
name                 : VMAC
prefix               :
enabled              : True
startAddress         : 12:22:33:44:55:00
endAddress           : 12:22:33:44:66:FF
freeIdCount          : 4608
rangeCategory        : CUSTOM
totalCount           : 4608
allocatedIdCount     : 0
defaultRange         : False
allocatorUri         : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/allocator
collectorUri         : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/collector
reservedIdCount      : 0
freeFragmentUri      : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/free-fragments?start=0&count=-1
allocatedFragmentUri : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/allocated-fragments?start=0&count=-1
uri                  : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a
category             : id-range-VMAC
eTag                 : fc0f67d3-642f-4545-806a-f2e8c9441536
created              : 2014-03-07 20:04:34.319
modified             : 2014-03-07 20:04:34.319


</pre>
Create a new VMAC Address Pool Range with the custom addresses, and the returned new Address Range resource object created.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVAddressRange

#### SYNOPSIS

Create an Address Range.

#### SYNTAX

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt; [-Start] &lt;String&gt; [-End] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVAddressRange [-PoolType] &lt;String&gt; [-RangeType] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will assist with creating a new Address Pool Range.  The support Address Pool Types are MAC Addresses (VMAC), Fibre Channel/FCoE World Wide Name (VWWN), and Server Serial Number (VSN).

When creating new Address Pool Ranges, the Generated Range Type will allocate 1,048,576 MAC or WWN addresses, whereas it will allocate 46,656 Serial Numbers.

If you specify a Custom Range Type, you must specify a range of addresses no smaller than 128, and no more than 1,048,576 per range.

Custom Address Ranges must adhere to the following format rules:

* The MAC Address must be IEEE Compliant, and the format must be XH:XX:XX:XX:XX:XX,
where H must be 0, 2, 4, 6, 8, A, C or E.

Example:  12:22:33:44:55:00

* The WWN Address must be IEEE compliant, and the format must be 10:00:XH:XX:XX:XX:XX:XX,
where H must be 0, 2, 4, 6, 8, A, C or E.

Example:  10:00:6C:9F:06:B0:00:00

* The Serial Number addresses must start with VCU, and cannot contain more than 10 characters total.

Example:  VCU1234567

#### PARAMETERS


`-PoolType <String>`

	Specify the Pool Type the new Range will be assinged to.  Accepted values are: 

  
 * VMAC 
 * VWWN 
 * VSN 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-RangeType <String>`

	The type of Address Range to create.  Accepted values are: 

  
 * Generated 
 * Custom 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>Generated </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Start <String>`

	The starting address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-End <String>`

	The ending address in the range.  Cannot overlap with other address ranges. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
<tr>
<td>Position?</td>
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Newly created and assigned Address Pool Range resource object.
 <p>
#### RELATED LINKS

* [Get-HPOVAddressPool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:> New-HPOVAddressRange -PoolType vmac -RangeType Generated

</pre>
Create a new Appliance generated VMAC Pool Range.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:> New-HPOVAddressRange vwwn Custom 10:00:6C:9F:06:B0:00:00 10:00:6C:9F:06:BF:FF:FF

</pre>
Create a new VWWN Address Pool Range with the custom addresses.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:> New-HPOVAddressRange vmac Custom 12:22:33:44:55:00 12:22:33:44:66:FF
type                 : Range
name                 : VMAC
prefix               :
enabled              : True
startAddress         : 12:22:33:44:55:00
endAddress           : 12:22:33:44:66:FF
freeIdCount          : 4608
rangeCategory        : CUSTOM
totalCount           : 4608
allocatedIdCount     : 0
defaultRange         : False
allocatorUri         : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/allocator
collectorUri         : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/collector
reservedIdCount      : 0
freeFragmentUri      : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/free-fragments?start=0&count=-1
allocatedFragmentUri : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a/allocated-fragments?start=0&count=-1
uri                  : /rest/id-pools/vmac/ranges/814bbeba-5f36-4a5b-a606-d65189eb8a1a
category             : id-range-VMAC
eTag                 : fc0f67d3-642f-4545-806a-f2e8c9441536
created              : 2014-03-07 20:04:34.319
modified             : 2014-03-07 20:04:34.319


</pre>
Create a new VMAC Address Pool Range with the custom addresses, and the returned new Address Range resource object created.

            
            

***
<div align=right><a href="#Top">Top</a></div>


