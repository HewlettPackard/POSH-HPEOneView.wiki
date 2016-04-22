<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVServerProfileConnection

#### SYNOPSIS

Create network connection for a server profile.

#### SYNTAX

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-userDefined] &lt;SwitchParameter&gt; [-mac] &lt;String&gt; [-wwnn] &lt;String&gt; [-wwpn] &lt;String&gt; [-bootable] &lt;SwitchParameter&gt; [-priority] &lt;String&gt; [-arrayWwpn] &lt;String&gt; [-lun] &lt;Int32&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-userDefined] &lt;SwitchParameter&gt; [-mac] &lt;String&gt; [-bootable] &lt;SwitchParameter&gt; [-priority] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-bootable] &lt;SwitchParameter&gt; [-priority] &lt;String&gt; [-arrayWwpn] &lt;String&gt; [-lun] &lt;Int32&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-bootable] &lt;SwitchParameter&gt; [-priority] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-userDefined] &lt;SwitchParameter&gt; [-mac] &lt;String&gt; [-wwnn] &lt;String&gt; [-wwpn] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [-userDefined] &lt;SwitchParameter&gt; [-mac] &lt;String&gt; [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVServerProfileConnection [-connectionID] &lt;Int32&gt; [-connectionType] &lt;String&gt; [-network] &lt;Object&gt; [[-portId] &lt;String&gt;] [[-name] &lt;String&gt;] [[-requestedBW] &lt;Int32&gt;] [[-ApplianceConnection] &lt;Array&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper function to assist with connections when creating (New-HPOVServerProfile) or editing (Set-HPOVProfile) a server profile.

#### PARAMETERS


`-connectionID [<Int32>]`

	Aliases [-id] 

 The numeric identifier for this connection.  Connections are normally numbered sequentially from 1 within each profile. 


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
<td>1 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-connectionType [<String>]`

	Aliases [-type] 

 Optional network type to be used for this connection ("Ethernet" or "FibreChannel"). 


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
<td>Ethernet </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-network [<Object>]`

	The Network (Ethernet or Fibre Channel) or Network Set resource object to be used with this connection.  Can either be the Name, URI, or object obtained with Get-HPOVNetwork or Get-HPOVNetworkSet. 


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


`-portId [<String>]`

	Identifies the port (FlexNIC) used for this connection. The port can be automatically selected by specifying 'Auto' when creating the connection.  'None' is a valid portID for an unconfigured, and unmapped Connection.  If you wish to specify the specific port, the portId format is "[adapter_type_prefix] [adapter_id]:[subport_id]". 

  
 G7 only:  For LOM ports, the valid portId prefix will be "Lom" 
 Gen8 only:  For FlexLOMs, the valid portId prefix will be "Flb" 
 Mezzanine adapter prefix is "Mezz" 
  
 An example of a FlexLOM 1, FlexNIC 1a interface would be "Flb 1:1a".  An example Mezzanine 2, FlexNIC 2c interface would be "Mezz 2:2c" 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-name [<String>]`

	A string used to identify the respective connection. The connection name is case insensitive, limited to 63 characters and must be unique within the profile. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-requestedBW [<Int32>]`

	Requested bandwidth (in Mbps) to be used for this connection. 

  
 Default: 2500 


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
<td>2500 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-userDefined <SwitchParameter>`

	Use to specify user defined address values 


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


`-mac <String>`

	Requested MAC address of the connection.  Must be specified if setting WWPN and WWNN, and the connection is mapped to a FlexHBA. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-wwnn <String>`

	Requested WWNN address of the connection. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-wwpn <String>`

	Requested WWPN address of the connection. 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-bootable <SwitchParameter>`

	Specify to configure bootable settings.  If omitted, then the connection is not bootable, and -priority is set to  

 NotBootable. 
  
 Default: False 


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


`-priority <String>`

	Optional boot option for this connection, but Required if -bootable is specified.  Accepted values are NotBootable, Primary or Secondary. When the Connection Type is Ethernet, this affects PXE boot.  If the Connection Type is FibreChannel, this enables BfS settings.  

  
 Default: NotBootable 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>NotBootable </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-arrayWwpn <String>`

	Target array WWPN 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-lun <Int32>`

	Target LUN ID 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Returns a connection object which may be used during profile creation with the New-HPOVServerProfile Cmdlet.
 <p>
#### RELATED LINKS

* [New-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile) 
* [Get-HPOVServerProfileConnetionList] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfileConnetionList)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $net41 = Get-HPOVNetwork "Net-41"
PS C:\> $con41 = New-HPOVServerProfileConnection 1 Ethernet $net41
    

</pre>
Create a Network Connection ID 1, that is assigned to Net41 network, with Auto Port assignment.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $con41 = Get-HPOVNetwork "Net-41" | New-HPOVServerProfileConnection -connectionId 1 -connectionType Ethernet

</pre>
Create a Network Connection ID 1, that is assigned to Net41 network, with Auto Port assignment.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $con41 = Get-HPOVNetwork "FCoE Fabric A" | New-HPOVServerProfileConnection -connectionId 1 -connectionType FibreChannel

</pre>
Create a Network Connection ID 1, that is assigned to the FCoE network 'FCoE Fabric A', with Auto Port assignment.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $net42 = Get-HPOVNetwork "Net-42"
PS C:\> $con42 = New-HPOVServerProfileConnection -connectionId 2 -connectionType Ethernet -network $net42 -bootable -priority Primary
    

</pre>
Create a Server Profile Connection ID 2, assigned to Net42 that is PXE Primary bootable.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $conFabricA = Get-HPOVNetwork "Fabric A" | New-HPOVServerProfileConnection -connectionId 3 -connectionType FibreChannel -bootable -priority Primary -arrayWwpn '20:21:00:02:AC:00:15:2C' -lun 1

</pre>
Create a Server Profile Connection ID 3, assigned to Fabric A that is FC BfS Primary bootable.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> $con41 =  Get-HPOVNetwork "Net-41" | New-HPOVServerProfileConnection -connectionId 1 -connectionType Ethernet -userdefined -mac 11:22:33:44:55:66 -name "VLAN41 Prod Net"

</pre>
Create a Network Connection ID 1, that is assigned to Net41 network, with Auto Port assignment and custom MAC Address.
 
<pre>-------------------------- EXAMPLE 7 --------------------------
        
PS C:\> $con41 =  Get-HPOVNetwork 'Fabric A' | New-HPOVServerProfileConnection -connectionId 3 -connectionType FibreChannel -userdefined -mac 11:22:33:44:55:66 -wwpn 10:00:00:00:a1:55:1b:8f -wwnn 20:00:00:00:a1:55:1b:8f -name "VC FF Fabric A Connection"

</pre>
Create a Network Connection ID 3, that is assigned to a FibreChannel network, with Auto Port assignment and user defined hardware address values.

            
            

***
<div align=right><a href="#Top">Top</a></div>


