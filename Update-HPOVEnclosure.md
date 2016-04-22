<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Update-HPOVEnclosure

#### SYNOPSIS

Update or Refresh an enclosure.

#### SYNTAX

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [[-ApplianceConnection] &lt;Array&gt;] [-Refresh] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [[-ApplianceConnection] &lt;Array&gt;] [-Reapply] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will update or refresh an enclosure.  An Enclosure Refresh will instruct HPE OneView to go inventory the enclosure and update any missing management configurations.

Use the -Refresh switch for scenarios where adding an enclosure results in a warning or critical error when a BL server cannot be managed due to an existing _HPOneViewAdmin account that cannot be reset or too many HP SSO Certificates are configured (iLO supports no more than 5) and you have manually cleared the HP SSO list and/or removed the _HPOneViewAdmin account.

#### PARAMETERS


`-Enclosure [<Object>]`

	Provide the Enclosure name, URI or Object, or [System.Array] of names, URIs or Objects to refresh/update. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Refresh <SwitchParameter>`

	Refresh the enclosure to fix configuration issues. 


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


`-Reapply <SwitchParameter>`

	Reapply the Enclosure Configuration. 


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


`-Monitor [<SwitchParameter>]`

	Wait for the update task to complete. 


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


`-WhatIf [<SwitchParameter>]`

	 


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


`-Confirm [<SwitchParameter>]`

	 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Enclosure resource.
 <p> _**System.Array**_
 <p> Multiple Enclosure resources.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Update-HPOVLogicalEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVLogicalEnclosure) 
* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVLogicalEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalEnclosure) 
* [Add-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure) 
* [Invoke-HPOVcmMigration] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVcmMigration) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVEnclosure -Refresh

</pre>
Refresh all available enclosures, from all connected sessions.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Update-HPOVEnclosure Enclosure1 -Refresh -ApplianceConnection MyAppliance.domain.com

</pre>
Refresh 'Enclosure1' enclosure.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Update-HPOVEnclosure

#### SYNOPSIS

Update or Refresh an enclosure.

#### SYNTAX

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-Refresh] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-Reapply] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-UpdateFromEG] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will update or refresh an enclosure.  An Enclosure Refresh will instruct HP OneView to go inventory the enclosure and update any missing management configurations.  An Enclosure Update from EG will re-apply the Enclosure Group configuration for compliance.

Use the -Refresh switch for scenarios where adding an enclosure results in a warning or critical error when a BL server cannot be managed due to an existing _HPOneViewAdmin account that cannot be reset or too many HP SSO Certificates are configured (iLO supports no more than 5) and you have manually cleared the HP SSO list and/or removed the _HPOneViewAdmin account.

#### PARAMETERS


`-Enclosure [<Object>]`

	Optional. Provide the Enclosure name, URI or Object, or [System.Array] of names, URIs or Objects to refresh/update. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Refresh <SwitchParameter>`

	Refresh the enclosure to fix configuration issues. 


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


`-UpdateFromEG <SwitchParameter>`

	Aliases [-update] 

 Update the Enclosure configuration from the associated Enclosure Group. 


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


`-Reapply <SwitchParameter>`

	Reapply the Enclosure Configuration. 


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


`-Monitor [<SwitchParameter>]`

	Optional. Wait for the update task to complete. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Enclosure resource.
 <p> _**System.Array**_
 <p> Multiple Enclosure resources.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Add-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure) 
* [Invoke-HPOVcmMigration] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVcmMigration) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVEnclosure -Refresh

</pre>
Refresh all available enclosures.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Update-HPOVEnclosure Enclosure1 -Refresh

</pre>
Refresh 'Enclosure1' enclosure.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Update-HPOVEnclosure -UpdateFromEG

</pre>
Re-apply Enclosure Group settings all available enclosures.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Update-HPOVEnclosure Enclosure1 -UpdateFromEG

</pre>
Re-apply Enclosure Group settings 'Enclosure1' enclosure.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Update-HPOVEnclosure

#### SYNOPSIS

Update or Refresh an enclosure.

#### SYNTAX

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-Refresh] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-Reapply] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Update-HPOVEnclosure [[-Enclosure] &lt;Object&gt;] [-UpdateFromEG] &lt;SwitchParameter&gt; [[-Monitor] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will update or refresh an enclosure.  An Enclosure Refresh will instruct HP OneView to go inventory the enclosure and update any missing management configurations.  An Enclosure Update from EG will re-apply the Enclosure Group configuration for compliance.

Use the -Refresh switch for scenarios where adding an enclosure results in a warning or critical error when a BL server cannot be managed due to an existing _HPOneViewAdmin account that cannot be reset or too many HP SSO Certificates are configured (iLO supports no more than 5) and you have manually cleared the HP SSO list and/or removed the _HPOneViewAdmin account.

#### PARAMETERS


`-Enclosure [<Object>]`

	Optional. Provide the Enclosure name or [System.Array] of names to refresh/update. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Refresh <SwitchParameter>`

	Refresh the enclosure to fix configuration issues. 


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


`-UpdateFromEG <SwitchParameter>`

	Aliases [-update] 

 Update the Enclosure configuration from the associated Enclosure Group. 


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


`-Reapply <SwitchParameter>`

	Reapply the Enclosure Configuration. 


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


`-Monitor [<SwitchParameter>]`

	Optional. Wait for the update task to complete. 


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
_**System.Management.Automation.PSCustomObject**_
 <p> Single Enclosure resource.
 <p> _**System.Array**_
 <p> Multiple Enclosure resources.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async task Resource object for monitoring the enclosure import process.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Add-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVEnclosure) 
* [Remove-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVEnclosure) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Update-HPOVEnclosure -Refresh

</pre>
Refresh all available enclosures.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Update-HPOVEnclosure Enclosure1 -Refresh

</pre>
Refresh 'Enclosure1' enclosure.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Update-HPOVEnclosure -UpdateFromEG

</pre>
Re-apply Enclosure Group settings all available enclosures.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Update-HPOVEnclosure Enclosure1 -UpdateFromEG

</pre>
Re-apply Enclosure Group settings 'Enclosure1' enclosure.

            
            

***
<div align=right><a href="#Top">Top</a></div>


