<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVServerHardwareType

#### SYNOPSIS

Retrieve Server Hardware Type resource(s).

#### SYNTAX

<pre><code> Get-HPOVServerHardwareType [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of server hardware types.  This includes information about the type of server, adapter layout and features, and possible server BIOS settings.  This Cmdlet is also used with the New-HPOVServerProfile Cmdlet to retrieve the list of BIOS settings and adapters to configure.

#### PARAMETERS


`-Name [<String>]`

	The name of the server hardware type resource to be returned.  All server hardware type resources will be returned if omitted. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

  
 The path where the resource will be exported to, in JSON text format. 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Server Hardware type
 <p> _**System.Array**_
 <p> Multiple Server Hardware types.
 <p>
#### RELATED LINKS

* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile) 
* [New-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVServerProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $sht = Get-HPOVServerHardwareType

</pre>
Return all the server hardware types on the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $shtBL460Gen81 = Get-HPOVServerHardwareType -name "BL460 Gen8 1"

</pre>
Return the "BL460 Gen8 1" server hardware type on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVServerHardwareType

#### SYNOPSIS

Retrieve Server Hardware Type resource(s).

#### SYNTAX

<pre><code> Get-HPOVServerHardwareType [[-name] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of server hardware types.  This includes information about the type of server, adapter layout and features, and possible server BIOS settings.  This cmdlet is also used with the New-HPOVProfile cmdlet to retrieve the list of BIOS settings and adapters to configure.

#### PARAMETERS


`-name [<String>]`

	The name or URI of the server hardware type resource to be returned.  All server hardware type resources will be returned if omitted. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Server Hardware type
 <p> _**System.Array**_
 <p> Multiple Server Hardware types.
 <p>
#### RELATED LINKS

* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile) 
* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $sht = Get-HPOVServerHardwareType

</pre>
Return all the server hardware types on the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $shtBL460Gen81 = Get-HPOVServerHardwareType -name "BL460 Gen8 1"

</pre>
Return the "BL460 Gen8 1" server hardware type on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVServerHardwareType

#### SYNOPSIS

Retrieve Server Hardware Type resource(s).

#### SYNTAX

<pre><code> Get-HPOVServerHardwareType [[-name] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of server hardware types.  This includes information about the type of server, adapter layout and features, and possible server BIOS settings.  This cmdlet is also used with the New-HPOVProfile cmdlet to retrieve the list of BIOS settings and adapters to configure.

#### PARAMETERS


`-name [<String>]`

	The name or URI of the server hardware type resource to be returned.  All server hardware type resources will be returned if omitted. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Server Hardware type
 <p> _**System.Array**_
 <p> Multiple Server Hardware types.
 <p>
#### RELATED LINKS

* [Get-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile) 
* [New-HPOVProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $sht = Get-HPOVServerHardwareType

</pre>
Return all the server hardware types on the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $shtBL460Gen81 = Get-HPOVServerHardwareType -name "BL460 Gen8 1"

</pre>
Return the "BL460 Gen8 1" server hardware type on the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>


