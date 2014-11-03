<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

New-HPOVStorageVolume

#### SYNOPSIS

Create a Storage Volume resource.

#### SYNTAX
<pre><code>
New-HPOVStorageVolume [-volumeName] &lt;String&gt; [[-description] &lt;String&gt;] [-poolName] &lt;String&gt; [-capacity] &lt;Int64&gt; [[-full] &lt;SwitchParameter&gt;] [[-shared] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
New-HPOVStorageVolume [-volumeName] &lt;String&gt; [-VolumeTemplate] &lt;Object&gt; [[-capacity] &lt;Int64&gt;] [[-shared] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet will display all or a specific storage volumes created on the HP OneView appliance.  A specific storage volume can be searched for by using the Name.  Use the List switch to display a report of the requested volume(s).

If the Storage Volume Template Global Policy is enabled, a valid Storage Volume Template must be provided.

#### PARAMETERS
`-volumeName <String>`

Aliases [-Name] 

 Storage Volume Name. Device Volume created on the storage system will be this name without spaces. 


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

 `-description [<String>]`

Optional. Provide a description for the volume. 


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

 `-VolumeTemplate <Object>`

Aliases [-template, -svt] 

 Optional. Specify the Storage Volume Template Name, URI or Resource. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-poolName <String>`

Aliases [-pool] 

 Required. Storage Pool name. 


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

 `-capacity <Int64>`

Aliases [-size] 

 Max volume capacity in GB.  e.g. 20 to specify 20GB. 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-full [<SwitchParameter>]`

Include this switch to enable Thick volume provisioning.  Omit to specify Thin storage provisioning. 

 Default: Thin 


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

 `-shared [<SwitchParameter>]`

Include this switch to mark the Storage Volume Template as a Shareable resource for shared volume access. 

 Default: Private 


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

_System.String_

        Storage Volume Template Name or URI 
_System.Management.Automation.PSCustomObject_

        Storage Volume Template resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

        Async create task

    

#### RELATED LINKS

* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolume) 
* [Remove-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVStorageVolume) 
* [Get-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolumeTemplate) 
* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolumeTemplatePolicy) 
* [Set-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVStorageVolumeTemplate) 
* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStoragePool) 
* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVStoragePool)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> New-HPOVStorageVolume -name TestVol1 -PoolName PoolR1 -Size 60

</pre></code>
Create a 60GB private, thin provisioned volume named 'TestVol1' from the 'PoolR1' Storage Pool.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $svt = Get-HPOVStorageVolumeTemplate SVT_120GB_R5
PS C:\> $svt | New-HPOVStorageVolume testvol3 -capacity 90 | Wait-HPOVTaskComplete

</pre></code>
Create a 90GB volume named 'TestVol1', using the 'SVT_120GB_R5' Storage Volume Template, then wait for volume to be provisioned.

            
            
***
<div align=right><a href="#Top">Top</a></div>

