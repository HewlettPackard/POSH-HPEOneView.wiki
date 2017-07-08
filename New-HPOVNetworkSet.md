<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## New-HPOVNetworkSet
<p>
Create a new Network Set.

### SYNTAX
<p>
<pre><code>New-HPOVNetworkSet [-Name] &lt;String&gt; [-Networks] &lt;Object&gt; [-UntaggedNetwork] &lt;Object&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Network Set and connection type resource.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MaximumBandwidth &lt;Int32&gt;<p>
Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>10000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the new Network Set resource to be created.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Networks &lt;Object&gt;<p>
Aliases [-networkUris]
Ethernet Network Name(s), URI(')s or Resource Object(s).

<table><tbody><tr><td>Aliases</td><td>networkUris</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TypicalBandwidth &lt;Int32&gt;<p>
Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UntaggedNetwork &lt;Object&gt;<p>
Aliases [-untagged, -native, -untaggedNetworkUri]
Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network.

<table><tbody><tr><td>Aliases</td><td>untagged, native, untaggedNetworkUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Collections.ArrayList **_
 
If bandwidth settings are specified, the newly created Network Set resource is returned
 _**System.Management.Automation.PSCustomObject**_
 
If no bandwidth settings specified, an async task object is returned


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $networks = 'blue','green','yellow' | % { Get-HPOVNetwork $_ -type Ethernet }
PS C:\> New-HPOVNetworkSet -name "Production Networks" -Networks $networks -UntaggedNetwork $networks[1]

</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set, with 'Green' as the UntaggedNetowrk for the specified appliance connection.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow -TypicalBandwidth 1000 -MaximumBandwidth 5000
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', setting the Typical and Maximum Bandwidth.



### Related Links

* [Get-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)
* [New-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## New-HPOVNetworkSet
<p>
Create a new Network Set.

### SYNTAX
<p>
<pre><code>New-HPOVNetworkSet [-Name] &lt;String&gt; [-Networks] &lt;Object&gt; [-UntaggedNetwork] &lt;Object&gt; [-TypicalBandwidth] &lt;Int32&gt; [-MaximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Network Set and connection type resource.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -MaximumBandwidth &lt;Int32&gt;<p>
Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>10000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the new Network Set resource to be created.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Networks &lt;Object&gt;<p>
Aliases [-networkUris]
Ethernet Network Name(s), URI(')s or Resource Object(s).

<table><tbody><tr><td>Aliases</td><td>networkUris</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -TypicalBandwidth &lt;Int32&gt;<p>
Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UntaggedNetwork &lt;Object&gt;<p>
Aliases [-untagged, -native, -untaggedNetworkUri]
Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network.

<table><tbody><tr><td>Aliases</td><td>untagged, native, untaggedNetworkUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Collections.ArrayList **_
 
If bandwidth settings are specified, the newly created Network Set resource is returned
 _**System.Management.Automation.PSCustomObject**_
 
If no bandwidth settings specified, an async task object is returned


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $networks = 'blue','green','yellow' | % { Get-HPOVNetwork $_ -type Ethernet }
PS C:\> New-HPOVNetworkSet -name "Production Networks" -Networks $networks -UntaggedNetwork $networks[1]

</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set, with 'Green' as the UntaggedNetowrk for the specified appliance connection.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow -TypicalBandwidth 1000 -MaximumBandwidth 5000
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', setting the Typical and Maximum Bandwidth.



### Related Links

* [Get-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)
* [New-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## New-HPOVNetworkSet
<p>
Create a new Network Set.

### SYNTAX
<p>
<pre><code>New-HPOVNetworkSet [-Name] &lt;String&gt; [-Networks] &lt;Object&gt; [-UntaggedNetwork] &lt;Object&gt; [-typicalBandwidth] &lt;Int32&gt; [-maximumBandwidth] &lt;Int32&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Network Set and connection type resource.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value.

Default Value: ${Global:ConnectedSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
The name of the new Network Set resource to be created.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Networks &lt;Object&gt;<p>
Aliases [-networkUris]
Ethernet Network Name(s), URI(')s or Resource Object(s).

<table><tbody><tr><td>Aliases</td><td>networkUris</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UntaggedNetwork &lt;Object&gt;<p>
Aliases [-untagged, -native, -untaggedNetworkUri]
Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network.

<table><tbody><tr><td>Aliases</td><td>untagged, native, untaggedNetworkUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -maximumBandwidth &lt;Int32&gt;<p>
Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>10000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -typicalBandwidth &lt;Int32&gt;<p>
Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**System.Array**_
 
If bandwidth settings are specified, the newly created Network Set resource is returned.

 _**System.Management.Automation.PSCustomObject**_
 
If no bandwidth settings specified, an async task object is returned.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', on all connected appliances.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $networks = 'blue','green','yellow' | % { Get-HPOVNetwork $_ -type Ethernet  }
PS C:\> New-HPOVNetworkSet -name "Production Networks" -Networks $networks -UntaggedNetwork $networks[1] 

</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set, with 'Green' as the UntaggedNetowrk for the specified appliance connection.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow -TypicalBandwidth 1000 -MaximumBandwidth 5000
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', setting the Typical and Maximum Bandwidth.



### Related Links

* [Get-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)
* [New-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## New-HPOVNetworkSet
<p>
Create a new Network Set.

### SYNTAX
<p>
<pre><code>New-HPOVNetworkSet [-name] &lt;name&gt; [-networks] &lt;networks&gt;[ [-untaggedNetwork] &lt;untaggedNetwork&gt;][ [-typicalBandwidth] &lt;typicalBandwidth&gt;][ [-maximumBandwidth] &lt;maximumBandwidth&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Create a new Network Set and connection type resource.


### Parameters

-name &lt;name&gt;<p>
The name of the new Network Set resource to be created.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -networks &lt;networks&gt;<p>
Aliases [-networkUris]
Ethernet Network Name(s), URI(')s or Resource Object(s).

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -untaggedNetwork &lt;untaggedNetwork&gt;<p>
Aliases [-untagged, -native, -untaggedNetworkUri]
Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -typicalBandwidth &lt;typicalBandwidth&gt;<p>
Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>2500</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -maximumBandwidth &lt;maximumBandwidth&gt;<p>
Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>5</td></tr><tr><td>Default value</td><td>10000</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Array**_
 
If bandwidth settings are specified, the newly created Network Set resource and its associated Connection Template are returned.

 _**System.Management.Automation.PSCustomObject**_
 
If no bandwidth settings specified, an async task object is returned.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $newNetworkSet = New-HPOVNetworkSet -name "My Ethernet Networks" -networkUris @("/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800","/rest/ethernet-networks/6363f572-15b3-4c52-a1dc-29e5f692fb9d", "/rest/ethernet-networks/eb0cadc8-2102-47f0-b00e-31dd9a30b140") -untaggedNetworkUri "/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800" -typicalBandwidth 2500 -maximumbandwidth 5000
</pre>
Return the newly created Network Set resource.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $network20 = Get-HPOVNetwork -name "blue" -type "Ethernet"
PS C:\> $network30 = Get-HPOVNetwork -name "green" -type "Ethernet"
PS C:\> $network40 = Get-HPOVNetwork -name "yellow" -type "Ethernet"
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetworkUri $network20.uri -networkUris @($network20.uri,$network30.uri,$network40.uri)

</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow
</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow'.



### Related Links

* [Get-HPOVNetworkSet](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet)
* [New-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork)
* [Get-HPOVNetwork](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


***
<div align=right><a href="#Top">Top</a></div>
