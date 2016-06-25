<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVStorageVolumeTemplatePolicy

#### SYNOPSIS

Set Storage Volume Template Global Policy

#### SYNTAX

<pre><code> Set-HPOVStorageVolumeTemplatePolicy  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Enable] &lt;SwitchParameter&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Disable] &lt;SwitchParameter&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

By default, Storage Volumes can be created without reference to a Storage Volume Template.  This Cmdlet will allow the administrator to change the global policy setting.  Use with caution, as this will prevent copying Server Profiles that contain attached Storage Volumes.

#### PARAMETERS


`-Enable <SwitchParameter>`

	Switch to enable the policy 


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


`-Disable <SwitchParameter>`

	Switch to disable the policy 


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
_**System.Boolean**_
 <p> Returned boolean value after changing policy.
 <p>
#### RELATED LINKS

* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy) 
* [Gew-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Gew-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume) 
* [New-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolume) 
* [Remove-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolume)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStorageVolumeTemplatePolicy
Appliance               Name                          Value
---------               ----                          -----
MyAppliance.domain.com  StorageVolumeTemplateRequired true
MyAppliance2.domain.com StorageVolumeTemplateRequired true

PS C:\> Set-HPOVStorageVolumeTemplatePolicy -disable

Appliance               Name                          Value
---------               ----                          -----
MyAppliance.domain.com  StorageVolumeTemplateRequired false
MyAppliance2.domain.com StorageVolumeTemplateRequired false


</pre>
Get the Storage Volume Template Global Policy setting, then disable it for all connected appliances.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVStorageVolumeTemplatePolicy

#### SYNOPSIS

Set Storage Volume Template Global Policy

#### SYNTAX

<pre><code> Set-HPOVStorageVolumeTemplatePolicy  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Enable] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Disable] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

By default, Storage Volumes can be created without reference to a Storage Volume Template.  This cmdlet will allow the administrator to change the global policy setting.  Use with caution, as this will prevent copying Server Profiles that contain attached Storage Volumes.

#### PARAMETERS


`-Enable <SwitchParameter>`

	Switch to enable the policy 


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


`-Disable <SwitchParameter>`

	Switch to disable the policy 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Boolean**_
 <p> Returned boolean value after changing policy.
 <p>
#### RELATED LINKS

* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy) 
* [Gew-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Gew-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume) 
* [New-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolume) 
* [Remove-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolume)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStorageVolumeTemplatePolicy
True

PS C:\> Set-HPOVStorageVolumeTemplatePolicy -disable

</pre>
Get the Storage Volume Template Global Policy setting, then disable it.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVStorageVolumeTemplatePolicy

#### SYNOPSIS

Set Storage Volume Template Global Policy

#### SYNTAX

<pre><code> Set-HPOVStorageVolumeTemplatePolicy  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Enable] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVStorageVolumeTemplatePolicy [-Disable] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

By default, Storage Volumes can be created without reference to a Storage Volume Template.  This cmdlet will allow the administrator to change the global policy setting.  Use with caution, as this will prevent copying Server Profiles that contain attached Storage Volumes.

#### PARAMETERS


`-Enable <SwitchParameter>`

	Switch to enable the policy 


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


`-Disable <SwitchParameter>`

	Switch to disable the policy 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Boolean**_
 <p> Returned boolean value after changing policy.
 <p>
#### RELATED LINKS

* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy) 
* [Gew-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Gew-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolume) 
* [New-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolume) 
* [Remove-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolume)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStorageVolumeTemplatePolicy
True

PS C:\> Set-HPOVStorageVolumeTemplatePolicy -disable


</pre>
Get the Storage Volume Template Global Policy setting, then disable it.

            
            

***
<div align=right><a href="#Top">Top</a></div>


