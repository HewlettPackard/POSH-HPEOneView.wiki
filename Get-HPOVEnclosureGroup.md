<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVEnclosureGroup

#### SYNOPSIS

Retrieve Enclosure Group resource(s).

#### SYNTAX

<pre><code> Get-HPOVEnclosureGroup [[-Name] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of Enclosure Group resources, or a single Enclosure Group with the specified name.

#### PARAMETERS


`-Name [<String>]`

	The name of the Enclosure Group resource to be returned.  All enclosure group resources will be returned if omitted. 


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

 Full path and file name to save the output of Get-HPOVEnclosureGroup 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.EnclosureGroup [System.Management.Automation.PSCustomObject]**_
 <p> Single Enclosure Group
 <p> _**System.Collections.ArrayList <HPOneView.EnclosureGroup>**_
 <p> Multiple Enclosure Groups
                         
 The matching enclosure group resources.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [Get-HPOVLogicalEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLogicalEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $enclosures = Get-HPOVEnclosureGroup

</pre>
Return all the enclosure groups managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $enclosure = Get-HPOVEnclosureGroup "A"

</pre>
Return the enclosure group resource with name "A".

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVEnclosureGroup

#### SYNOPSIS

Retrieve Enclosure Group resource(s).

#### SYNTAX

<pre><code> Get-HPOVEnclosureGroup [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of Enclosure Group resources, or a single Enclosure Group with the specified name.

#### PARAMETERS


`-name [<String>]`

	The name of the Enclosure Group resource to be returned.  All enclosure group resources will be returned if omitted. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 Optional. Full path and file name to save the output of Get-HPOVEnclosureGroup 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.EnclosureGroup [System.Management.Automation.PSCustomObject]**_
 <p> Single Enclosure Group
 <p> _**System.Array**_
 <p> Multiple Enclosure Groups
                         
 The matching enclosure group resources.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $enclosures = Get-HPOVEnclosureGroup

</pre>
Return all the enclosure groups managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $enclosure = Get-HPOVEnclosureGroup "A"

</pre>
Return the enclosure group resource with name "A".

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVEnclosureGroup

#### SYNOPSIS

Retrieve Enclosure Group resource(s).

#### SYNTAX

<pre><code> Get-HPOVEnclosureGroup [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of Enclosure Group resources, or a single Enclosure Group with the specified name.

#### PARAMETERS


`-name [<String>]`

	The name of the Enclosure Group resource to be returned.  All enclosure group resources will be returned if omitted. 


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


`-exportFile [<String>]`

	Aliases [-x, -export] 

 Optional. Full path and file name to save the output of Get-HPOVEnclosureGroup 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single Enclosure Group
 <p> _**System.Array**_
 <p> Multiple Enclosure Groups
                         
 The matching enclosure group resources.
 <p>
#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVEnclosureGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $enclosures = Get-HPOVEnclosureGroup

</pre>
Return all the enclosure groups managed by this appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $enclosure = Get-HPOVEnclosureGroup "A"

</pre>
Return the enclosure group resource with name "A".

            
            

***
<div align=right><a href="#Top">Top</a></div>


