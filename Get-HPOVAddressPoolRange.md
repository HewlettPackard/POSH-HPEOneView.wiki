<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVAddressPoolRange
<p>
Retrieve Address Pool Range information.

### SYNTAX
<p>
<pre><code>Get-HPOVAddressPoolRange [-Type] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVAddressPoolRange [-InputObject] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
THis Cmdlet will display configured Address Pool Ranges defined on an HPE OneView appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-Pool]

Specify the type of Address Range Pool, or the Address Pool object fro Get-HPOVAddressPool.  Allowed values are:

	* IPv4
	* VMAC
	* VWWN
	* VSN
	* All

Default: All

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>all</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;Object&gt;<p>
Aliases [-Pool]

Specify the type of Address Range Pool, or the Address Pool object fro Get-HPOVAddressPool.  Allowed values are:

	* IPv4
	* VMAC
	* VWWN
	* VSN
	* All

Default: All

<table><tbody><tr><td>Aliases</td><td>Pool</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>all</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.AddressPool [System.Management.Automation.PSCustomObject]**_

 Address Pool resource object.




### Return Values

_**HPOneView.Appliance.AddressPoolRange [System.Management.Automation.PSCustomObject]**_

 

Single Address Pool Range object.


 _**System.Collections.ArrayList &lt;HPOneView.Appliance.AddressPoolRange&gt;**_

 

Collection of Address Pool Range(s).




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
[PS] C:\> Get-HPOVAddressPoolRange
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00       62:79:84:5F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:92:5a:1f:b0:00:00 10:00:92:5a:1f:bf:ff:ff
VSN  True    Generated 46656   1         46655     0        VCGBWAB000              VCGBWABZZZ
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00       F6:38:E6:9F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:ce:58:fa:50:00:00 10:00:ce:58:fa:5f:ff:ff
VSN  True    Generated 46656   0         46656     0        VCGA290000              VCGA290ZZZ

</pre>
Get all configured Address Pool Ranges from all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
[PS] C:\> Get-HPOVAddressPoolRange vmac
Name Enabled Category  Total   Allocated Available Reserved Start             End
---- ------- --------  -----   --------- --------- -------- -----             ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00 62:79:84:5F:FF:FF
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00 F6:38:E6:9F:FF:FF

</pre>
Get a specific Address Pool Range type (VMAC) from all connected appliances.



### Related Links

* [Get-HPOVAddressPool](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPool)
* [New-HPOVAddressPoolRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressPoolRange)
* [Remove-HPOVAddressPoolRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVAddressPoolRange)
* [Get-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPoolSubnet)
* [New-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressPoolSubnet)
* [Set-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAddressPoolSubnet)
* [Remove-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVAddressPoolSubnet)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVAddressPoolRange
<p>
Retrieve Address Pool Range information.

### SYNTAX
<p>
<pre><code>Get-HPOVAddressPoolRange [-Type] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>
 <pre><code>Get-HPOVAddressPoolRange [-InputObject] &lt;Object&gt;[ [-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
THis Cmdlet will display configured Address Pool Ranges defined on an HPE OneView appliance.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -InputObject &lt;Object&gt;<p>
Aliases [-Pool]

Specify the type of Address Range Pool, or the Address Pool object fro Get-HPOVAddressPool.  Allowed values are:

* IPv4
* VMAC
* VWWN
* VSN
* All

Default: All

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>all</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Type &lt;Object&gt;<p>
Aliases [-Pool]

Specify the type of Address Range Pool, or the Address Pool object fro Get-HPOVAddressPool.  Allowed values are:

* IPv4
* VMAC
* VWWN
* VSN
* All

Default: All

<table><tbody><tr><td>Aliases</td><td>Pool</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>all</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.AddressPool [System.Management.Automation.PSCustomObject]**_

 Address Pool resource object.




### Return Values

_**HPOneView.Appliance.AddressPoolRange [System.Management.Automation.PSCustomObject]**_

 

Single Address Pool Range object.


 _**System.Collections.ArrayList &lt;HPOneView.Appliance.AddressPoolRange&gt;**_

 

Collection of Address Pool Range(s).




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
[PS] C:\> Get-HPOVAddressPoolRange
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00       62:79:84:5F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:92:5a:1f:b0:00:00 10:00:92:5a:1f:bf:ff:ff
VSN  True    Generated 46656   1         46655     0        VCGBWAB000              VCGBWABZZZ
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00       F6:38:E6:9F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:ce:58:fa:50:00:00 10:00:ce:58:fa:5f:ff:ff
VSN  True    Generated 46656   0         46656     0        VCGA290000              VCGA290ZZZ

</pre>
Get all configured Address Pool Ranges from all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
[PS] C:\> Get-HPOVAddressPoolRange vmac
Name Enabled Category  Total   Allocated Available Reserved Start             End
---- ------- --------  -----   --------- --------- -------- -----             ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00 62:79:84:5F:FF:FF
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00 F6:38:E6:9F:FF:FF

</pre>
Get a specific Address Pool Range type (VMAC) from all connected appliances.



### Related Links

* [Get-HPOVAddressPool](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPool)
* [New-HPOVAddressPoolRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressPoolRange)
* [Remove-HPOVAddressPoolRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVAddressPoolRange)
* [Get-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressPoolSubnet)
* [New-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressPoolSubnet)
* [Set-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAddressPoolSubnet)
* [Remove-HPOVAddressPoolSubnet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVAddressPoolSubnet)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVAddressPoolRange
<p>
Retrieve Address Pool Range information.

### SYNTAX
<p>
<pre><code>Get-HPOVAddressPoolRange [-Pool] &lt;Object&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will display a specific Address Pool Range.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Pool &lt;Object&gt;<p>
Specify the type of Address Range Pool, or the Address Pool object fro Get-HPOVAddressPool.  Allowed values are:

* VMAC
* VWWN
* VSN
* All

Default: All

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>all</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**HPOneView.Appliance.AddressPool [System.Management.Automation.PSCustomObject]**_

 Address Pool object piped from Get-HPOVAddresPool.




### Return Values

_**HPOneView.Appliance.AddressPoolRange [System.Management.Automation.PSCustomObject]**_

 

Single Address Pool Range object.


 _**System.Collections.ArrayList &lt;HPOneView.Appliance.AddressPoolRange&gt;**_

 

Collection of Address Pool Range(s).




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVAddressPoolRange -range VMAC
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    GENERATED 1048576 0         1048576   0        8A:AD:88:90:00:00       8A:AD:88:9F:FF:FF

</pre>
Get the address pool ranges from the 'VMAC' pool.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
[PS] C:\> Get-HPOVAddressPool | Get-HPOVAddressPoolRange
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00       62:79:84:5F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:92:5a:1f:b0:00:00 10:00:92:5a:1f:bf:ff:ff
VSN  True    Generated 46656   1         46655     0        VCGBWAB000              VCGBWABZZZ
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00       F6:38:E6:9F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:ce:58:fa:50:00:00 10:00:ce:58:fa:5f:ff:ff
VSN  True    Generated 46656   0         46656     0        VCGA290000              VCGA290ZZZ

</pre>
Get all configured Address Pool Ranges from all connected appliances.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
[PS] C:\Users\clynch> Get-HPOVAddressPoolRange vmac
Name Enabled Category  Total   Allocated Available Reserved Start             End
---- ------- --------  -----   --------- --------- -------- -----             ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00 62:79:84:5F:FF:FF
VMAC True    Generated 1048576 0         1048576   0        F6:38:E6:90:00:00 F6:38:E6:9F:FF:FF

</pre>
Get a specific Address Pool Range type (VMAC) from all connected appliances.


 <pre> -------------------------- EXAMPLE 4 --------------------------<p>
[PS] C:\Users\clynch> Get-HPOVAddressPool -ApplianceConnection $con1 | Get-HPOVAddressPoolRange
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    Generated 1048576 2         1048574   0        62:79:84:50:00:00       62:79:84:5F:FF:FF
VWWN True    Generated 1048576 0         1048576   0        10:00:92:5a:1f:b0:00:00 10:00:92:5a:1f:bf:ff:ff
VSN  True    Generated 46656   1         46655     0        VCGBWAB000              VCGBWABZZZ

</pre>
Get all configured Address Pools form Get-HPOVAddressPool and a specific appliance, and display the configured ranges.



### Related Links

* [Get-HPOVAddressRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressRange)
* [New-HPOVAddressRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressRange)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVAddressPoolRange
<p>
Retrieve Address Pool Range information.

### SYNTAX
<p>
<pre><code>Get-HPOVAddressPoolRange [-Pool] &lt;Pool&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This CMDLET will display a specific Address Pool Range.


### Parameters

-Pool &lt;Pool&gt;<p>


<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.PSCustomObject**_
 Address Pool object piped from Get-HPOVAddresPool.


### Return Values

_**System.Array**_
 
Collection of Address Pool Range(s).

 _**System.Management.Automation.PSCustomObject**_
 
Single Address Pool Range object.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVAddressPoolRange -range VMAC
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    GENERATED 1048576 0         1048576   0        8A:AD:88:90:00:00       8A:AD:88:9F:FF:FF

</pre>
Get the address pool ranges from the 'VMAC' pool.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVAddressPool | Get-HPOVAddressPoolRange
Name Enabled Category  Total   Allocated Available Reserved Start                   End
---- ------- --------  -----   --------- --------- -------- -----                   ---
VMAC True    GENERATED 1048576 0         1048576   0        8A:AD:88:90:00:00       8A:AD:88:9F:FF:FF
VMAC True    GENERATED 1048576 8         1048568   0        D2:BE:DE:C0:00:00       D2:BE:DE:CF:FF:FF
VWWN False   GENERATED 1048576 0         0         0        10:00:3e:fd:a5:00:00:00 10:00:3e:fd:a5:0f:ff:ff
VWWN True    GENERATED 1048576 4         1048572   0        10:00:2e:36:fa:f0:00:00 10:00:2e:36:fa:ff:ff:ff
VSN  True    GENERATED 46656   1         46655     0        VCG3TKW000              VCG3TKWZZZ

</pre>
Get all configured Address Pools form Get-HPOVAddressPool, and display the configured ranges.



### Related Links

* [Get-HPOVAddressRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAddressRange)
* [New-HPOVAddressRange](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVAddressRange)


***
<div align=right><a href="#Top">Top</a></div>
