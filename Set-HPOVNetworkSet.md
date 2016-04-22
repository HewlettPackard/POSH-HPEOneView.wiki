<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVNetworkSet

#### SYNOPSIS

Modify an existing network set.

#### SYNTAX

<pre><code> Set-HPOVNetworkSet [-netSet] &lt;Object&gt; [[-name] &lt;String&gt;] [[-networks] &lt;Object&gt;] [[-untaggedNetwork] &lt;Object&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify a network set and/or its connection information.

#### PARAMETERS


`-netSet <Object>`

	The name of the network set resource to be modified. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-name [<String>]`

	The updated name value of the Network Set. 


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


`-networks [<Object>]`

	An array containing the updated list of networks.  May contain Network Names or URI's. 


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


`-untaggedNetwork [<Object>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 The Name or URI of the Untaggged, or Native Network for the Network Set. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-typicalBandwidth [<Int32>]`

	The updated Typical or Preferred bandwidth, in Mbps. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	The updated MAximum bandwidth, in Mbps. 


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
<td>7</td></tr>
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

	Aliases [-appliance] 

 The name of the appliance or list of appliances to execute the command against. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network Set resource
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Update Network Set resource task.
 <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [Remove-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetworkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $netset = Get-HPOVNetworkSet "Set-1"
PS C:\> $netset.maximumBandwidth = 5000
PS C:\> $netset.typicalBandwidth = 3000
PS C:\> Set-HPOVNetworkSet $netset

</pre>
Modify "Set-1" to be maximum bandwidth of 5000.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet NetSet-1 | Set-HPOVNetworkSet -name NewNetSet-1 -networks @(bluenet,rednet,greennet) -untagged bluenet

</pre>
Update 'NetSet-1' with a new name, adjust the networks, and set 'bluenet' as the Untagged Network.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVNetworkSet

#### SYNOPSIS

Modify an existing network set.

#### SYNTAX

<pre><code> Set-HPOVNetworkSet [-netSet] &lt;Object&gt; [[-name] &lt;String&gt;] [[-networks] &lt;Object&gt;] [[-untaggedNetwork] &lt;Object&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify a network set and/or its connection information.

#### PARAMETERS


`-netSet <Object>`

	The name of the network set resource to be modified. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-name [<String>]`

	The updated name value of the Network Set. 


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


`-networks [<Object>]`

	An array containing the updated list of networks.  May contain Network Names or URI's. 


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


`-untaggedNetwork [<Object>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 The Name or URI of the Untaggged, or Native Network for the Network Set. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-typicalBandwidth [<Int32>]`

	The updated Typical or Preferred bandwidth, in Mbps. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	The updated MAximum bandwidth, in Mbps. 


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
<td>7</td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network Set resource
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Update Network Set resource task.
 <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [Remove-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetworkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $netset = Get-HPOVNetworkSet "Set-1"
PS C:\> $netset.maximumBandwidth = 5000
PS C:\> $netset.typicalBandwidth = 3000
PS C:\> Set-HPOVNetworkSet $netset

</pre>
Modify "Set-1" to be maximum bandwidth of 5000.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet NetSet-1 | Set-HPOVNetworkSet -name NewNetSet-1 -networks @(bluenet,rednet,greennet) -untagged bluenet

</pre>
Update 'NetSet-1' with a new name, adjust the networks, and set 'bluenet' as the Untagged Network.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVNetworkSet

#### SYNOPSIS

Modify an existing network set.

#### SYNTAX

<pre><code> Set-HPOVNetworkSet [-netSet] &lt;Object&gt; [[-name] &lt;String&gt;] [[-networks] &lt;Object&gt;] [[-untaggedNetwork] &lt;Object&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Modify a network set and/or its connection information.

#### PARAMETERS


`-netSet <Object>`

	The name of the network set resource to be modified. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-name [<String>]`

	The updated name value of the Network Set. 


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


`-networks [<Object>]`

	An array containing the updated list of networks.  May contain Network Names or URI's. 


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


`-untaggedNetwork [<Object>]`

	Aliases [-untagged, -native, -untaggedNetworkUri] 

 The Name or URI of the Untaggged, or Native Network for the Network Set. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-typicalBandwidth [<Int32>]`

	The updated Typical or Preferred bandwidth, in Mbps. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-maximumBandwidth [<Int32>]`

	The updated MAximum bandwidth, in Mbps. 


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
<td>7</td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Network Set resource
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Update Network Set resource task.
 <p>
#### RELATED LINKS

* [New-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVNetworkSet) 
* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVNetworkSet) 
* [Remove-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVNetworkSet)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $netset = Get-HPOVNetworkSet "Set-1"
PS C:\> $netset.maximumBandwidth = 5000
PS C:\> $netset.typicalBandwidth = 3000
PS C:\> Set-HPOVNetworkSet $netset


</pre>
Modify "Set-1" to be maximum bandwidth of 5000.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVNetworkSet NetSet-1 | Set-HPOVNetworkSet -name NewNetSet-1 -networks @(bluenet,rednet,greennet) -untagged bluenet

</pre>
Update 'NetSet-1' with a new name, adjust the networks, and set 'bluenet' as the Untagged Network.

            
            

***
<div align=right><a href="#Top">Top</a></div>


