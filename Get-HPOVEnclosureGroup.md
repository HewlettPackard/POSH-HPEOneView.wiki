<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVEnclosureGroup

#### SYNOPSIS

Retrieve Enclosure Group resource(s).

#### SYNTAX
<pre><code>
Get-HPOVEnclosureGroup [[-name] &lt;String&gt;] [[-exportFile] &lt;String&gt;] [&lt;CommonParameters&gt;]
</code></pre>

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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    Single Enclosure Group

    
 
_System.Array_

    Multiple Enclosure Groups

    

#### RELATED LINKS

* [Get-HPOVEnclosure] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVEnclosure) 
* [New-HPOVEnclosureGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVEnclosureGroup)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $enclosures = Get-HPOVEnclosureGroup

</pre></code>
Return all the enclosure groups managed by this appliance.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $enclosure = Get-HPOVEnclosureGroup "A"

</pre></code>
Return the enclosure group resource with name "A".

            
            
***
<div align=right><a href="#Top">Top</a></div>

