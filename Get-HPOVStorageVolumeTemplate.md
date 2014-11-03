<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVStorageVolumeTemplate

#### SYNOPSIS

Retrieve Storage Volume Template (SVT) resource(s).

#### SYNTAX
<pre><code>
Get-HPOVStorageVolumeTemplate [[-templateName] &lt;String&gt;] [[-List] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Retrieve configured Storage Volume Template(s) from the appliance.

#### PARAMETERS
`-templateName [<String>]`

Aliases [-name] 

    OPTIONAL. The Storage Volume Template name. 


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

OPTIONAL. Display the Storage Volume Templates in a list. 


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

    Single Storage Volume Template

    
 
_System.Array_

    Multiple Storage Volume Template

    
 
_The matching Storage Volume Template resource(s)._
#### RELATED LINKS

* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVStorageVolumeTemplate) 
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVStorageVolumeTemplate) 
* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVStorageVolumeTemplatePolicy) 
* [Set-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVStorageVolumeTemplatePolicy)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStorageVolumeTemplate

</pre></code>
Get all available Storage Volume Templates.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageVolumeTemplate -templateName R5SVT-1

</pre></code>
Get the 'R5SVT-1' template.

            
            
***
<div align=right><a href="#Top">Top</a></div>

