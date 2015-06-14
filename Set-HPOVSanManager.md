
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVSanManager

#### SYNOPSIS

Update SAN Manager configuration

#### SYNTAX

<pre><code>Set-HPOVSanManager [-Name] &lt;String&gt; [[-Hostname] &lt;String&gt;] [[-Port] &lt;Int32&gt;] [[-Username] &lt;String&gt;] [[-Password] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates an existing SAN Manager configuration.  Can update the hostname/IP Address and credentials.  At least one optional parameter must be provided.

#### PARAMETERS

`-Name <String>`

Name of the SAN Manager to update. 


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

 `-Hostname [<String>]`

Updated Hostname or IP Address of the SAN Manager. 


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

 `-Port [<Int32>]`

Updated TCP Port of the SAN Manager. 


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

 `-Username [<String>]`

Updated Username used to authenticate and manage the SAN Manager. 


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

 `-Password [<String>]`

Updated Password used to authenticate and manage the SAN Manager. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Update async task.


#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Set-HPOVSanManager -name BNA.contoso.com -hostname bna.newdomain.com
PS C:\> Wait-HPOVTaskComplete $task
                        

</pre>
Update the existing Brocade Network Advisor SAN Manager's hostname with the new value.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $task = Set-HPOVSanManager -name BNA.contoso.com -username newadmin -password updatedpassword
PS C:\> Wait-HPOVTaskComplete $task


</pre>
Update the existing Brocade Network Advisor SAN Manager's username and password.

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVSanManager

#### SYNOPSIS

Update SAN Manager configuration

#### SYNTAX

<pre><code>Set-HPOVSanManager [-Name] &lt;String&gt; [[-Hostname] &lt;String&gt;] [[-Port] &lt;Int32&gt;] [[-Username] &lt;String&gt;] [[-Password] &lt;String&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates an existing SAN Manager configuration.  Can update the hostname/IP Address and credentials.  At least one optional parameter must be provided.

#### PARAMETERS

`-Name <String>`

Name of the SAN Manager to update. 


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

 `-Hostname [<String>]`

Updated Hostname or IP Address of the SAN Manager. 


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

 `-Port [<Int32>]`

Updated TCP Port of the SAN Manager. 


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

 `-Username [<String>]`

Updated Username used to authenticate and manage the SAN Manager. 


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

 `-Password [<String>]`

Updated Password used to authenticate and manage the SAN Manager. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]_

Update async task.


#### RELATED LINKS

* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $task = Set-HPOVSanManager -name BNA.contoso.com -hostname bna.newdomain.com
PS C:\> Wait-HPOVTaskComplete $task
                

</pre>
Update the existing Brocade Network Advisor SAN Manager's hostname with the new value.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $task = Set-HPOVSanManager -name BNA.contoso.com -username newadmin -password updatedpassword
PS C:\> Wait-HPOVTaskComplete $task


</pre>
Update the existing Brocade Network Advisor SAN Manager's username and password.

            
            
***
<div align=right><a href="#Top">Top</a></div>


