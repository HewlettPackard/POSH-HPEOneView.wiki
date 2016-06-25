<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX

<pre><code> Update-HPOVSanManager [-SANManager] &lt;Object&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name or Object of a single or multiple SAN Managers.

#### PARAMETERS


`-SANManager <Object>`

	Aliases [-Name] 

 Managed SAN Name or Object to update. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Storage.SanManager [System.Management.Automation.PSCustomObject]**_
 <p> SAN Manager resource object from Get-HPOVSanManager.
 <p> _**System.Array**_
 <p> Multiple SAN Manager resource objects from Get-HPOVSanManager.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async Task to update SAN Manager
 <p> _**System.Array**_
 <p> Single or Multiple Resources
 <p>
#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com | Wait-HPOVTaskComplete

</pre>
Refreshes the SAN Manager
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager | Wait-HPOVTaskComplete

</pre>
Refreshes all SAN Managers on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX

<pre><code> Update-HPOVSanManager [-SANManager] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name, URI or Object of a single or multiple SAN Managers.

#### PARAMETERS


`-SANManager <Object>`

	Aliases [-Name] 

 Managed SAN Name, URI or Object to update. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Array**_
 <p> Multiple Async Tasks to update SAN Managers
 <p> _**>HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async Task to update SAN Manager
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Single or Multiple Resources
 <p>
#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com

</pre>
Refreshes the SAN Manager
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager

</pre>
Refreshes all SAN Managers on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Update-HPOVSanManager

#### SYNOPSIS

Refresh SAN Manager and it's configuration.

#### SYNTAX

<pre><code> Update-HPOVSanManager [-SANManager] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to refresh a SAN Managers configuration.  You can provide the Name, URI or Object of a single or multiple SAN Managers.

#### PARAMETERS


`-SANManager <Object>`

	Aliases [-Name] 

 Managed SAN Name, URI or Object to update. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Array**_
 <p> Multiple SAN Manager resources
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Single SAN Manager resource
 <p>

#### OUTPUTS
_**System.Array**_
 <p> Single or Multiple Resources
 <p>
#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVSanManager -name bna.contoso.com

</pre>
Refreshes the SAN Manager
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager | Update-HPOVSanManager

</pre>
Refreshes all SAN Managers on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>


