<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVManagedSan

#### SYNOPSIS

Retrieve Managed SAN resource(s).

#### SYNTAX

<pre><code> Get-HPOVManagedSan [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet is used to display or list the available Managed SAN resources in the appliance.

#### PARAMETERS


`-Name [<String>]`

	Managed SAN Name to retrieve. 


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
_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 <p> Single Resource
 <p> _**System.Collections.ArrayList <HPOneView.Storage.ManagedSan>**_
 <p> Multiple Resources
 <p>
#### RELATED LINKS

* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan) 
* [Show-HPOVSanEndpoint] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVSanEndpoint) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVManagedSan
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True

</pre>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVManagedSan "Fabric A"
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True


</pre>
Show the 'Fabric A' Managed SAN resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVManagedSan

#### SYNOPSIS

Retrieve Managed SAN resource(s).

#### SYNTAX

<pre><code> Get-HPOVManagedSan [[-Name] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to display or list the available Managed SAN resources in the appliance.

#### PARAMETERS


`-Name [<String>]`

	OPTIONAL. Managed SAN Name to retrieve. 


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

	Display the Managed SAN resources in list format for easier reading. Default will be resource object. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Storage.ManagedSan [System.Management.Automation.PSCustomObject]**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p>
#### RELATED LINKS

* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVManagedSan -list
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True

</pre>
Fabric B Ready OK     BNA Managed Fabric B Zoned             True
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVManagedSan "Fabric A"

</pre>
Show the 'Fabric A' Managed SAN resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVManagedSan

#### SYNOPSIS

Retrieve Managed SAN resource(s).

#### SYNTAX

<pre><code> Get-HPOVManagedSan [[-Name] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet is used to display or list the available Managed SAN resources in the appliance.

#### PARAMETERS


`-Name [<String>]`

	OPTIONAL. Managed SAN Name to retrieve. 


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

	Display the Managed SAN resources in list format for easier reading. Default will be resource object. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Resource
 <p> _**System.Array**_
 <p> Multiple Resources
 <p>
#### RELATED LINKS

* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Add-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVManagedSan -list
Name     State Status Network              Zoned Automated Zoning
----     ----- ------ -------              ----- ----------------
Fabric A Ready OK     BNA Managed Fabric A Zoned             True
Fabric B Ready OK     BNA Managed Fabric B Zoned             True
        

</pre>
Display a list of the managed SAN Fabrics.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVManagedSan "Fabric A"

</pre>
Show the 'Fabric A' Managed SAN resource object.

            
            

***
<div align=right><a href="#Top">Top</a></div>


