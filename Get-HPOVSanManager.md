<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVSanManager

#### SYNOPSIS

Retrieve SAN Manager resource(s).

#### SYNTAX

<pre><code>Get-HPOVSanManager  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will return the configured SAN Manager(s).

#### PARAMETERS


`-SanManager [<String>]`

	 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Deprecated.  Generate a table formated list of all or the specific SAN Manager. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_HPOneView.Storage.SanManager [System.Management.Automation.PSCustomObject]_

Single SAN Manager resource

 
_System.Array_

Multiple SAN Manager resources


#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVSanManager

</pre>
Get all SAN Manager resource objects.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager
Name                        SAN Manager Type          Version  State Managed SANs         Unimported SANs
----                        ----------------          -------  ----- ------------         ---------------
bna.contoso.com             Brocade Network Advisor   12.1.5.5 Ready {Fabric A, Fabric B} None
Local Direct Attach Manager Direct Attach SAN Manager 1.0.0    Ready None                 None


</pre>
Display all SAN Managers in a list.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVSanManager

#### SYNOPSIS

Retrieve SAN Manager resource(s).

#### SYNTAX

<pre><code>Get-HPOVSanManager  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will return the configured SAN Manager(s).

#### PARAMETERS


`-SanManager [<String>]`

	 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Deprecated.  Generate a table formated list of all or the specific SAN Manager. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_HPOneView.Storage.SanManager [System.Management.Automation.PSCustomObject]_

Single SAN Manager resource

 
_System.Array_

Multiple SAN Manager resources


#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVSanManager

</pre>
Get all SAN Manager resource objects.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager
Name                        SAN Manager Type          Version  State Managed SANs         Unimported SANs
----                        ----------------          -------  ----- ------------         ---------------
bna.contoso.com             Brocade Network Advisor   12.1.5.5 Ready {Fabric A, Fabric B} None
Local Direct Attach Manager Direct Attach SAN Manager 1.0.0    Ready None                 None


</pre>
Display all SAN Managers in a list.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVSanManager

#### SYNOPSIS

Retrieve SAN Manager resource(s).

#### SYNTAX

<pre><code>Get-HPOVSanManager  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will return the configured SAN Manager(s).

#### PARAMETERS


`-SanManager [<String>]`

	 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Generate a table formated list of all or the specific SAN Manager. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single SAN Manager resource

 
_System.Array_

Multiple SAN Manager resources


#### RELATED LINKS

* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVSanManager) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVSanManager

</pre>
Get all SAN Manager resource objects.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVSanManager -list
Name                        SAN Manager Type          Version  State Managed SANs         Unimported SANs
----                        ----------------          -------  ----- ------------         ---------------
bna.contoso.com             Brocade Network Advisor   12.1.5.5 Ready {Fabric A, Fabric B} None
Local Direct Attach Manager Direct Attach SAN Manager 1.0.0    Ready None                 None
    

</pre>
Display all SAN Managers in a list.

            
            

***
<div align=right><a href="#Top">Top</a></div>


