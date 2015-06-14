
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVProfileAttachVolume

#### SYNOPSIS

Create volume attachment object for a server profile.

#### SYNTAX

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [[-LunIdType] &lt;String&gt;] [[-LunID] &lt;Int32&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper CMDLET to assist with attaching Storage Volumes when creating (New-HPOVProfile) a server profile.  The returned resource will contain a volume storage PowerShell resource to attach to a Server Profile.

#### PARAMETERS

`-VolumeID [<Int32>]`

Aliases [-id] 

 The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array. 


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

 `-Volume [<Object>]`

The Volume Name, URI or Object to attach. 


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

 `-LunIdType [<String>]`

Aliases [-type] 

 Optional.  Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value. 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-LunID [<Int32>]`

The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-ProfileConnectionID [<Int32>]`

Optional. The Server Profile Connection ID.  If value is not provided, the New-HPOVProfile will attempt to detect the FC connection that will map to the Volume. 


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
<td>0 </td></tr>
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

    Storage Volume Name or URI 
_System.Management.Automation.PSCustomObject_

    Storage Volume Resource object

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Returns a storage volume attachment object which may be used during profile creation.  Returned resource:


#### RELATED LINKS

* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfile) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVProfile) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolume)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $attachVolume = New-HPOVProfileAttachVolume -volumeid 1 -volume Volume1

</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet, providing a manual Host LUN ID.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $attachVolume = New-HPOVStorageVolume Volume1 | Get-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1 -evenpathdisabled\

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet, providing a manual Host LUN ID and disabling FC Even Path.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1
PS C:\> $volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVProfileAttachVolume -volumeid 2
PS C:\> $attachVolumes = @($volume1,$volume2)


</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume cmdlet, and pipe the resource objects to the Get-HPOVProfileAttachVolume cmdlet, saving to $attachVolumes array.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVProfileAttachVolume

#### SYNOPSIS

Create volume attachment object for a server profile.

#### SYNTAX

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [[-Volume] &lt;Object&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-full] &lt;SwitchParameter&gt;] [[-permanent] &lt;SwitchParameter&gt;] [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [[-Volume] &lt;Object&gt;] [-Name] &lt;Object&gt; [-StoragePool] &lt;Object&gt; [[-StorageSystem] &lt;Object&gt;] [[-Capacity] &lt;Int64&gt;] [[-full] &lt;SwitchParameter&gt;] [[-permanent] &lt;SwitchParameter&gt;] [[-LunIdType] &lt;String&gt;] [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>New-HPOVProfileAttachVolume [-VolumeID] &lt;Int32&gt; [-Volume] &lt;Object&gt; [-LunIdType] &lt;String&gt; [-LunID] &lt;Int32&gt; [[-ProfileConnectionID] &lt;Int32&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

A helper CMDLET to assist with attaching Storage Volumes when creating (New-HPOVProfile) a server profile.  The returned resource will contain a volume storage PowerShell resource to attach to a Server Profile.

#### PARAMETERS

`-VolumeID [<Int32>]`

Aliases [-id] 

 The numeric identifier for this volume.  Does not pertain to exported LUN ID value on array. 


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

 `-Volume [<Object>]`

The Volume Name, URI or Object to attach. 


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

 `-Name <Object>`

 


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

 `-StoragePool <Object>`

 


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

 `-StorageSystem [<Object>]`

 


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

 `-Capacity [<Int64>]`

 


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
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-full [<SwitchParameter>]`

 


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

 `-permanent [<SwitchParameter>]`

 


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

 `-LunIdType [<String>]`

Aliases [-type] 

 Optional.  Specify Auto or Manual for the LUN ID assignment type.  If Manual, use the -LunID parameter and provide a numerical value. 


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
<td>Auto </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>

 `-LunID <Int32>`

The Host LUN ID numerical value that will be configured in the Volume export on the Storage System.  Accepted range: 0-254 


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

 `-ProfileConnectionID [<Int32>]`

Optional. The Server Profile Connection ID.  If value is not provided, the New-HPOVProfile will attempt to detect the FC connection that will map to the Volume. 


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
<td>0 </td></tr>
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

    Storage Volume Name or URI 
_System.Management.Automation.PSCustomObject_

    Storage Volume Resource object

#### OUTPUTS

_HPOneView.Profile.SanVolume [System.Management.Automation.PSCustomObject]_

Returns a storage volume attachment object which may be used during profile creation.  Returned resource:


#### RELATED LINKS

* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVProfile) 
* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVProfile) 
* [Get-HPOVStorageVolume] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolume)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $attachVolume = New-HPOVProfileAttachVolume -volumeid 1 -volume Volume1

</pre>
Create a Volume Attach object that maps to the 'Volume1' storage volume with an Auto assigned Host LUN ID.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $attachVolume = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet, providing a manual Host LUN ID.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $attachVolume = New-HPOVStorageVolume Volume1 | Get-HPOVProfileAttachVolume -volumeid 1 -lunidtype manual -lunid 1 -evenpathdisabled

</pre>
Get the 'Volume1' Storage Volume via the Get-HPOVStorageVolume cmdlet, and pipe the resource object to the Get-HPOVProfileAttachVolume cmdlet, providing a manual Host LUN ID and disabling FC Even Path.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> $volume1 = Get-HPOVStorageVolume Volume1 | New-HPOVProfileAttachVolume -volumeid 1
PS C:\> $volume2 = Get-HPOVStorageVolume SharedVolume1 | New-HPOVProfileAttachVolume -volumeid 2
PS C:\> $attachVolumes = @($volume1,$volume2)


</pre>
Get the 'Volume1' and 'SharedVolume1' Storage Volumes via the Get-HPOVStorageVolume cmdlet, and pipe the resource objects to the Get-HPOVProfileAttachVolume cmdlet, saving to $attachVolumes array.
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> $attachVolume1 = Get-HPOVStoragePool CPG_R5_1 | New-HPOVProfileAttachVolume -volumeid 1 -name "PrivateVol1" -capacity 100

</pre>


            
            
***
<div align=right><a href="#Top">Top</a></div>


