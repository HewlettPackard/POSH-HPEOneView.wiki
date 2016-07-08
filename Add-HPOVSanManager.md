<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Add-HPOVSanManager

#### SYNOPSIS

Add a supported SAN Manager

#### SYNTAX

<pre><code> Add-HPOVSanManager [-Type] &lt;String&gt; [-Hostname] &lt;String&gt; [[-Port] &lt;Int32&gt;] [-Username] &lt;String&gt; [-Password] &lt;String&gt; [[-UseSsl] &lt;SwitchParameter&gt;] [[-Async] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Add-HPOVSanManager [-Type] &lt;String&gt; [-Hostname] &lt;String&gt; [[-Port] &lt;Int32&gt;] [-SnmpUserName] &lt;String&gt; [[-SnmpAuthLevel] &lt;String&gt;] [[-SnmpAuthProtocol] &lt;String&gt;] [[-SnmpAuthPassword] &lt;String&gt;] [[-SnmpPrivProtocol] &lt;String&gt;] [[-SnmpPrivPassword] &lt;String&gt;] [[-Async] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add a new SAN Manager to the appliance.  SAN Managers are hardware or software systems that manage SANs. The SAN Managers resource enables you to bring SAN management systems and the SANs they manage under management of the appliance. You can associate the managed SANs to Fibre Channel networks on the appliance when creating a (New-HPOVNetwork) or updating an existing (Set-HPOVNetwork) Fibre Channel Network Resource. This enables the appliance to automate zoning to make the SANs visible to server profiles. Zoning defines connections between Fibre Channel endpoints. Zones are a group of endpoints that can communicate with each other. Open SANs allow communication between all endpoints.

Supported SAN Managers are:

* Brocade SAN Network Advisor
* HPE Networking 5900CP  (FC or FCoE)
* HPE Networking 5900AF (FC-only)
* Cisco Nexus (FC or FCoE)
* Cisco MDS (FC-only)
	
Please see the HPE OneView Support Matrix for supported versions.

#### PARAMETERS


`-Type <String>`

	SAN Manager type to add.  Accepted values are: 

  
 * bna or Brocade Network Advisor 
 * HP (HPN 5900CP or HPN 5900AF) 
 * Cisco 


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


`-Hostname <String>`

	FQDN or IP Address of the SAN Manager 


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


`-Port [<Int32>]`

	TCP Port of the SAN Manager.  The default port for Brocade Network Advisor is '5989'.  The default port for HPN 5900CP is '161'. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Username <String>`

	Username used to authenticate and manage the SAN Manager.  This is only applicable for BNA SAN Manager. 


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


`-Password <String>`

	Password used to authenticate and manage the SAN Manager.  This is only applicable for BNA SAN Manager. 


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


`-SnmpUserName <String>`

	The SNMPv3 Community User Name. 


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


`-SnmpAuthLevel [<String>]`

	The SNMPv3 Authentication Level.  Allowed values are: 

  
 * None- No Security is required, only the SNMPv3 UserName is provided. 
 * AuthOnly- SNMPv3 Authentication Encryption Security Level only. Must also provide -SnmpAuthProtocol and -SnmpAuthPassword parameters. 
 * AuthAndPriv - SNMPv3 Authentication Encryption Security and Privacy Levels. Must also provide -SnmpAuthProtocol, -SnmpAuthPassword, -SnmpPrivProtocol and -SnmpPrivPassword parameters. 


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
<td>None </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpAuthProtocol [<String>]`

	SNMPv3 Password Encryption Protocol. Allowed values are: 

  
 * SHA 
 * MD5 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpAuthPassword [<String>]`

	SNMPv3 UserName Password. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpPrivProtocol [<String>]`

	SNMPv3 Privacy Protocol.  Allowed values are: 

  
 * AES 
 * DES 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpPrivPassword [<String>]`

	SNMPv3 Privacy Encryption Password. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-UseSsl [<SwitchParameter>]`

	Use to enable SSL communication with the SAN Manager (specifically for the BNA SAN Manager type.) 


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


`-Async [<SwitchParameter>]`

	Return the asyncronous task immediately. 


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
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task.
 <p>
#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager) 
* [Show-HPOVSanEndpoint] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSanEndpoint) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Add-HPOVSanManager -type BNA -hostname BNA.contoso.com -username Administrator -password password -usessl
PS C:\> Wait-HPOVTaskComplete $task
                        

</pre>
Add a new Brocade Network Advisor SAN Manager.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Add-HPOVSanManager

#### SYNOPSIS

Add a supported SAN Manager

#### SYNTAX

<pre><code> Add-HPOVSanManager [-Type] &lt;String&gt; [-Hostname] &lt;String&gt; [[-Port] &lt;Int32&gt;] [-Username] &lt;String&gt; [-Password] &lt;String&gt; [[-UseSsl] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Add-HPOVSanManager [-Type] &lt;String&gt; [-Hostname] &lt;String&gt; [[-Port] &lt;Int32&gt;] [-Username] &lt;String&gt; [-Password] &lt;String&gt; [-SnmpUserName] &lt;String&gt; [[-SnmpAuthLevel] &lt;String&gt;] [[-SnmpAuthProtocol] &lt;String&gt;] [[-SnmpAuthPassword] &lt;String&gt;] [[-SnmpPrivProtocol] &lt;String&gt;] [[-SnmpPrivPassword] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add a new SAN Manager to the appliance.  SAN Managers are hardware or software systems that manage SANs. The SAN Managers resource enables you to bring SAN management systems and the SANs they manage under management of the appliance. You can associate the managed SANs to Fibre Channel networks on the appliance when creating a (New-HPOVNetwork) or updating an existing (Set-HPOVNetwork) Fibre Channel Network Resource. This enables the appliance to automate zoning to make the SANs visible to server profiles. Zoning defines connections between Fibre Channel endpoints. Zones are a group of endpoints that can communicate with each other. Open SANs allow communication between all endpoints.

Supported SAN Managers are 'Brocade SAN Network Advisor' and 'NP Networking 5900CP'.  Please see the HP OneView Support Matrix for supported versions.

#### PARAMETERS


`-Type <String>`

	SAN Manager type to add.  Accepted values are: 

  
 * bna or Brocade Network Advisor 
 * HP (HPN 5900CP) 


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


`-Hostname <String>`

	FQDN or IP Address of the SAN Manager 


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


`-Port [<Int32>]`

	TCP Port of the SAN Manager.  The default port for Brocade Network Advisor is '5989'.  The default port for HPN 5900CP is '161'. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Username <String>`

	Username used to authenticate and manage the SAN Manager.  For the HPN SAN Manager, this parameter corrisponds to the SSHUserAccount 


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


`-Password <String>`

	Password used to authenticate and manage the SAN Manager 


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


`-SnmpUserName <String>`

	The SNMPv3 Community User Name. 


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


`-SnmpAuthLevel [<String>]`

	The SNMPv3 Authentication Level.  Allowed values are: 

  
 * None - No Security is required, only the SNMPv3 UserName is provided. 
 * AuthOnly - SNMPv3 Authentication Encryption Security Level only. Must also provide -SnmpAuthProtocol and -SnmpAuthPassword parameters. 
 * AuthAndPriv - SNMPv3 Authentication Encryption Security and Privacy Levels. Must also provide -SnmpAuthProtocol, -SnmpAuthPassword, -SnmpPrivProtocol and -SnmpPrivPassword parameters. 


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
<td>None </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpAuthProtocol [<String>]`

	SNMPv3 Password Encryption Protocol. Allowed values are: 

  
 * SHA 
 * MD5 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpAuthPassword [<String>]`

	SNMPv3 UserName Password. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpPrivProtocol [<String>]`

	SNMPv3 Privacy Protocol.  Allowed values are: 

  
 * AES 
 * DES 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SnmpPrivPassword [<String>]`

	SNMPv3 Privacy Encryption Password. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-UseSsl [<SwitchParameter>]`

	Use to enable SSL communication with the SAN Manager (specifically for the BNA SAN Manager type.) 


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
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task.
 <p>
#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Add-HPOVSanManager -type BNA -hostname BNA.contoso.com -username Administrator -password password -usessl
PS C:\> Wait-HPOVTaskComplete $task
                        

</pre>
Add a new Brocade Network Advisor SAN Manager.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Add-HPOVSanManager

#### SYNOPSIS

Add a supported SAN Manager

#### SYNTAX

<pre><code> Add-HPOVSanManager [-Type] &lt;String&gt; [-Hostname] &lt;String&gt; [[-Port] &lt;Int32&gt;] [-Username] &lt;String&gt; [-Password] &lt;String&gt; [[-UseSsl] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add a new SAN Manager to the appliance.configuration.  Can update the hostname/IP Address and credentials.  At least one optional parameter must be provided.

#### PARAMETERS


`-Type <String>`

	SAN Manager type to add.  Currently HP OneView support Brocade Network Advisor.  Accepted value: 

  
 * bna or Brocade Network Advisor 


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


`-Hostname <String>`

	FQDN or IP Address of the SAN Manager 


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


`-Port [<Int32>]`

	TCP Port of the SAN Manager 

  
 Default: 5989 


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
<td>5989 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Username <String>`

	Username used to authenticate and manage the SAN Manager 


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


`-Password <String>`

	Password used to authenticate and manage the SAN Manager 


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


`-UseSsl [<SwitchParameter>]`

	Use to enable SSL communication with the SAN Manager 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Async task.
 <p>
#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Add-HPOVSanManager -type BNA -hostanem BNA.contoso.com -username Administrator -password password -usessl
PS C:\> Wait-HPOVTaskComplete $task
                        

</pre>
Add a new Brocade Network Advisor SAN Manager.

            
            

***
<div align=right><a href="#Top">Top</a></div>


