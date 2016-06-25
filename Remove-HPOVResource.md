<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Remove-HPOVResource

#### SYNOPSIS

Remove existing resource(s).

#### SYNTAX

<pre><code> Remove-HPOVResource [-Resource] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  
        
*** This Cmdlet will not prompt for delete confirmation. Please use with caution. ***

#### PARAMETERS


`-Resource <Object>`

	Aliases [-ro, -name, -uri, -nameOruri] 

 A resource to be deleted. Value can be either resource object, Name or URI. 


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


`-force [<SwitchParameter>]`

	Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HPE OneView API feature.  This does not override the -Confirm PowerShell option. 

 Not all resources support force-delete. 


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
 <p> A valid resource object first retrieved by a call to a Get-HPOV*** Cmdlet
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Removal async task.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Set-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVResource -Resource "/rest/resource/1234-5678-9123"

</pre>
Removes the resource specified by the URI.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"

</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -Resource $MyResourceObject


</pre>
Removes the resource $MyReSourceObject.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Remove-HPOVResource

#### SYNOPSIS

Remove existing resource(s).

#### SYNTAX

<pre><code> Remove-HPOVResource [-nameOruri] &lt;String&gt; [[-force] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Remove-HPOVResource [-resource] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  

*** This cmdlet will not prompt for delete confirmation. Please use with caution. ***

#### PARAMETERS


`-resource <Object>`

	Aliases [-ro] 

 A resource object to be deleted. The resource object should first be retrieved by a call to a Get-HPOVxxx call. 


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


`-nameOruri <String>`

	Aliases [-name, -uri] 

 The name or uri of the resource to be deleted. 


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


`-force [<SwitchParameter>]`

	Optional. Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HP OneView API feature.  This does not override the -Confirm PowerShell option. 

 Not all resources support force-delete. 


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
 <p> A valid resource object first retrieved by a call to a Get-HPOV*** cmdlet
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Removal async task.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Set-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVResource -nameOrUri "/rest/resource/1234-5678-9123"

</pre>
Removes the resource specified by the URI.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"

</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -resource $MyResourceObject


</pre>
Removes the resource $MyReSourceObject.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Remove-HPOVResource

#### SYNOPSIS

Remove existing resource(s).

#### SYNTAX

<pre><code> Remove-HPOVResource [-nameOruri] &lt;String&gt; [[-force] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Remove-HPOVResource [-resource] &lt;Object&gt; [[-force] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Removes a resource identified by either the resource uri or a resource object.  Remove-HPOVResource can be called with either -nameOrUri or -resource.  
        
*** This cmdlet will not prompt for delete confirmation. Please use with caution. ***

#### PARAMETERS


`-resource <Object>`

	Aliases [-ro] 

 A resource object to be deleted. The resource object should first be retrieved by a call to a Get-HPOVxxx call. 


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


`-nameOruri <String>`

	Aliases [-name, -uri] 

 The name or uri of the resource to be deleted. 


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


`-force [<SwitchParameter>]`

	Optional. Invoke switch force-delete the resource when OneView can no longer communicate with the resource and removal is needed.  -Force is not a PowerShell option, rather an HP OneView API feature.  This does not override the -Confirm PowerShell option. 

 Not all resources support force-delete. 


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
 <p> A valid resource object first retrieved by a call to a Get-HPOV*** cmdlet
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Removal async task.
 <p>
#### RELATED LINKS

* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest) 
* [New-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource) 
* [Set-HPOVResource] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Remove-HPOVResource -nameOrUri "/rest/resource/1234-5678-9123"

</pre>
Removes the resource specified by the URI.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Remove-HPOVResource -nameOrUri "ServerProfile-A"

</pre>
Removes the resource named "ServerProfile-A".  If multiple resources exist with the name "ServerProfile-A", an error is returned.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $MyResourceObject = send-hpovrequest "/rest/resource/1234-5678-9123"
PS C:\> Remove-HPOVResource -resource $MyResourceObject


</pre>
Removes the resource $MyReSourceObject.

            
            

***
<div align=right><a href="#Top">Top</a></div>


