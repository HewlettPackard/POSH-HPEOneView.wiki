<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVResource

#### SYNOPSIS

Update existing resource(s).

#### SYNTAX

<pre><code> Set-HPOVResource [-resource] &lt;Object&gt; [[-force] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will assist the user to update an existing resource.  The resource should first be retrieved with a 'Get-HPOV[resourcename]' Cmdlet.  The PowerShell resource may then be modified, followed by this 'Set-HPOVResource' Cmdlet.

#### PARAMETERS


`-resource <Object>`

	The modified resource that is to be updated. Can be resource object, name or URI. 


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


`-force [<String>]`

	Set to $true to force-update the resource.  Not all resources support force-update. 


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

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 
  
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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Resource Object to modify by either using Send-HPOVRequest with the resource URI, or the resource GET Cmdlet.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The modified resource or async task depending on the resource being modified.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Remove-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $profile = Get-HPOVServerProfile 'Profile 1'
PS C:\> $profile.name = "New Name"
PS C:\> Set-HPOVResource $profile


</pre>
Updates the name of the Server Profile resource.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVResource

#### SYNOPSIS

Update existing resource(s).

#### SYNTAX

<pre><code> Set-HPOVResource [-resource] &lt;Object&gt; [[-force] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This CMDLET will assist the user to update an existing resource.  The resource should first be retrieved with a 'Get-HPOV[resourcename]' CMDLET.  The PowerShell resource may then be modified, followed by this 'Set-HPOVResource' cmdlet.

#### PARAMETERS


`-resource <Object>`

	The modified resource that is to be updated 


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


`-force [<String>]`

	Set to $true to force-update the resource.  Not all resources support force-update. 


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
 <p> Resource Object to modify by either using Send-HPOVRequest with the resource URI, or the resource GET CMDLET.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The modified resource or async task depending on the resource being modified.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Remove-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $profile = Get-HPOVProfile 'Profile 1'
PS C:\> $profile.name = "New Name"
PS C:\> Set-HPOVResource $profile


</pre>
Updates the name of the Server Profile resource.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVResource

#### SYNOPSIS

Update existing resource(s).

#### SYNTAX

<pre><code> Set-HPOVResource [-resource] &lt;Object&gt; [[-force] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This CMDLET will assist the user to update an existing resource.  The resource should first be retrieved with a 'Get-HPOV[resourcename]' CMDLET.  The PowerShell resource may then be modified, followed by this 'Set-HPOVResource' cmdlet.

#### PARAMETERS


`-resource <Object>`

	The modified resource that is to be updated 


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


`-force [<String>]`

	Set to $true to force-update the resource.  Not all resources support force-update. 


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
 <p> Resource Object to modify by either using Send-HPOVRequest with the resource URI, or the resource GET CMDLET.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The modified resource or async task depending on the resource being modified.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Remove-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $profile = Get-HPOVProfile 'Profile 1'
PS C:\> $profile.name = "New Name"
PS C:\> Set-HPOVResource $profile


</pre>
Updates the name of the Server Profile resource.

            
            

***
<div align=right><a href="#Top">Top</a></div>


