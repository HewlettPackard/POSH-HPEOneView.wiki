<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVNetworkSet

#### SYNOPSIS

Create a new Network Set.

#### SYNTAX

<pre><code> New-HPOVNetworkSet [-Name] &lt;String&gt; [-Networks] &lt;Object&gt; [[-UntaggedNetwork] &lt;Object&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Network Set and connection type resource.

#### PARAMETERS


`-Name <String>`

	The name of the new Network Set resource to be created. 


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


`-Networks <Object>`

	Aliases [-networkUris] 

 Ethernet Network Name(s), URI(')s or Resource Object(s). 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-UntaggedNetwork [<Object>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network. 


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


`-typicalBandwidth [<Int32>]`

	Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>2500 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>10000 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> If bandwidth settings are specified, the newly created Network Set resource is returned.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no bandwidth settings specified, an async task object is returned.
 <p>
#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow

</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', on all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $networks = 'blue','green','yellow' | % { Get-HPOVNetwork $_ -type Ethernet -ApplianceConnection MyAppliance.domain.com }
PS C:\> New-HPOVNetworkSet -name "Production Networks" -Networks $networks -UntaggedNetwork $networks[1] -ApplianceConnection MyAppliance.domain.com


</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set, with 'Green' as the UntaggedNetowrk for the specified appliance connection.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow -TypicalBandwidth 1000 -MaximumBandwidth 5000

</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow', setting the Typical and Maximum Bandwidth.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVNetworkSet

#### SYNOPSIS

Create a new Network Set.

#### SYNTAX

<pre><code> New-HPOVNetworkSet [-name] &lt;String&gt; [-networks] &lt;Object&gt; [[-untaggedNetwork] &lt;Object&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Network Set and connection type resource.

#### PARAMETERS


`-name <String>`

	The name of the new Network Set resource to be created. 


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


`-networks <Object>`

	Aliases [-networkUris] 

 Ethernet Network Name(s), URI(')s or Resource Object(s). 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-untaggedNetwork [<Object>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network. 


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


`-typicalBandwidth [<Int32>]`

	Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>2500 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>10000 </td></tr>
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
 <p> If bandwidth settings are specified, the newly created Network Set resource and its associated Connection Template are returned.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no bandwidth settings specified, an async task object is returned.
 <p>
#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $newNetworkSet = New-HPOVNetworkSet -name "My Ethernet Networks" -networkUris @("/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800","/rest/ethernet-networks/6363f572-15b3-4c52-a1dc-29e5f692fb9d", "/rest/ethernet-networks/eb0cadc8-2102-47f0-b00e-31dd9a30b140") -untaggedNetworkUri "/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800" -typicalBandwidth 2500 -maximumbandwidth 5000

</pre>
Return the newly created Network Set resource.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $network20 = Get-HPOVNetwork -name "blue" -type "Ethernet"
PS C:\> $network30 = Get-HPOVNetwork -name "green" -type "Ethernet"
PS C:\> $network40 = Get-HPOVNetwork -name "yellow" -type "Ethernet"
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetworkUri $network20.uri -networkUris @($network20.uri,$network30.uri,$network40.uri)


</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow

</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow'.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVNetworkSet

#### SYNOPSIS

Create a new Network Set.

#### SYNTAX

<pre><code> New-HPOVNetworkSet [-name] &lt;String&gt; [-networks] &lt;Array&gt; [[-untaggedNetwork] &lt;String&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Create a new Network Set and connection type resource.

#### PARAMETERS


`-name <String>`

	The name of the new Network Set resource to be created. 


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


`-networks <Array>`

	Aliases [-networkUris] 

 Array of Ethernet Network URIs or Names. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-untaggedNetwork [<String>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 Network (from the above list) to be considered the "native" network in this set.  Traffic on this network will leave the Virtual Connect downlink port untagged.  When untagged traffic is received on this port, it will be mapped to this network. 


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


`-typicalBandwidth [<Int32>]`

	Optional preferred amount of bandwidth to assign, specified in Mbps.  Default value is 2500. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>2500 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	Optional maximum amount of bandwidth to assign, specified in Mbps.  Default value is 10000. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>10000 </td></tr>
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
 <p> If bandwidth settings are specified, the newly created Network Set resource and its associated Connection Template are returned.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no bandwidth settings specified, an async task object is returned.
 <p>
#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetwork) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetwork)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $newNetworkSet = New-HPOVNetworkSet -name "My Ethernet Networks" -networkUris @("/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800","/rest/ethernet-networks/6363f572-15b3-4c52-a1dc-29e5f692fb9d", "/rest/ethernet-networks/eb0cadc8-2102-47f0-b00e-31dd9a30b140") -untaggedNetworkUri "/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800" -typicalBandwidth 2500 -maximumbandwidth 5000

</pre>
Return the newly created Network Set resource.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $network20 = Get-HPOVNetwork -name "blue" -type "Ethernet"
PS C:\> $network30 = Get-HPOVNetwork -name "green" -type "Ethernet"
PS C:\> $network40 = Get-HPOVNetwork -name "yellow" -type "Ethernet"
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetworkUri $network20.uri -networkUris @($network20.uri,$network30.uri,$network40.uri)


</pre>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow

</pre>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow'.

            
            

***
<div align=right><a href="#Top">Top</a></div>


