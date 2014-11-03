<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

New-HPOVNetworkSet

#### SYNOPSIS

Create a new Network Set.

#### SYNTAX
<pre><code>
New-HPOVNetworkSet [-name] &lt;String&gt; [-networks] &lt;Array&gt; [[-untaggedNetwork] &lt;String&gt;] [[-typicalBandwidth] &lt;Int32&gt;] [[-maximumBandwidth] &lt;Int32&gt;] [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Array_

    If bandwidth settings are specified, the newly created Network Set resource and its associated Connection Template are returned.

    
 
_System.Management.Automation.PSCustomObject_

    If no bandwidth settings specified, an async task object is returned.

    

#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSet) 
* [New-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVNetwork) 
* [Get-HPOVNetwork] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetwork)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $newNetworkSet = New-HPOVNetworkSet -name "My Ethernet Networks" -networkUris @("/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800","/rest/ethernet-networks/6363f572-15b3-4c52-a1dc-29e5f692fb9d", "/rest/ethernet-networks/eb0cadc8-2102-47f0-b00e-31dd9a30b140") -untaggedNetworkUri "/rest/ethernet-networks/f0aa47e7-f90c-4165-ac69-56030ae36800" -typicalBandwidth 2500 -maximumbandwidth 5000

</pre></code>
Return the newly created Network Set resource.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $network20 = Get-HPOVNetwork -name "blue" -type "Ethernet"
PS C:\> $network30 = Get-HPOVNetwork -name "green" -type "Ethernet"
PS C:\> $network40 = Get-HPOVNetwork -name "yellow" -type "Ethernet"
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetworkUri $network20.uri -networkUris @($network20.uri,$network30.uri,$network40.uri)


</pre></code>
Get Ethernet Networks 'blue', 'green', and 'yellow', then create a new Network Set.
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> New-HPOVNetworkSet -name "Production Networks" -untaggedNetwork yellow -networks blue, green, yellow

</pre></code>
Create a new Network Set called "Production Networks", adding Ethernet Networks 'blue', 'green', and 'yellow'.

            
            
***
<div align=right><a href="#Top">Top</a></div>

