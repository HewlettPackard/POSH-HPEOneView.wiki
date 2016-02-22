<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Remove-HPOVUnmanagedDevice

#### SYNOPSIS

Remove an Unmanaged Device.

#### SYNTAX

	<pre><code>Remove-HPOVUnmanagedDevice [-UnmanagedDevice] &lt;Object&gt; [[-Force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this cmdlet to remove an Unmanaged Device from the appliance.

#### PARAMETERS


`-UnmanagedDevice <Object>`

	Alias [-name, -uri] 

 The Name, URI or Object of the Unmanaged Device to remove. 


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


`-Force [<SwitchParameter>]`

	Set to force-remove the resource. 

  
 When the request is accepted by the appliance, it does not return an Async Task Resource. 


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
 <p> Unmanaged Device resource object.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> When using the -Force parameter, a PSCustomObject is returned indicating successful removal of the resource.
 <p>
#### RELATED LINKS

* [Get-HPOVUnmanagedDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVUnmanagedDevice) 
* [New-HPOVUnmanagedDevice] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVUnmanagedDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVUnmanagedDevice MyDevice

</pre>
Remove the Unmanaged Device 'MyDevice' from the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Remove-HPOVUnmanagedDevice MyDevice -confirm:$false

</pre>
Remove the Unmanaged Device 'MyDevice' from the appliance and do not prompt for confirmation.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUnmanagedDevice | Remove-HPOVUnmanagedDevice

</pre>
Get all Unmanaged Devices on the appliance and remove them.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVUnmanagedDevice

#### SYNOPSIS

Remove an Unmanaged Device.

#### SYNTAX

	<pre><code>Remove-HPOVUnmanagedDevice [-UnmanagedDevice] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;] [[-WhatIf] &lt;SwitchParameter&gt;] [[-Confirm] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Use this cmdlet to remove an Unmanaged Device from the appliance.

#### PARAMETERS


`-UnmanagedDevice <Object>`

	Alias [-name, -uri] 

 The Name, URI or Object of the Unmanaged Device to remove. 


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


`-force [<SwitchParameter>]`

	 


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
 <p> Unmanaged Device resource object.
 <p>

#### OUTPUTS
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVUnmanagedDevice] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVUnmanagedDevice) 
* [New-HPOVUnmanagedDevice] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVUnmanagedDevice)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVUnmanagedDevice MyDevice

</pre>
Remove the Unmanaged Device 'MyDevice' from the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Remove-HPOVUnmanagedDevice MyDevice -confirm:$false

</pre>
Remove the Unmanaged Device 'MyDevice' from the appliance and do not prompt for confirmation.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVUnmanagedDevice | Remove-HPOVUnmanagedDevice

</pre>
Get all Unmanaged Devices on the appliance and remove them.

            
            

***
<div align=right><a href="#Top">Top</a></div>


