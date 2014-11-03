<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVLicense

#### SYNOPSIS

Gets the installed licenses on the appliance.

#### SYNTAX
<pre><code>
Get-HPOVLicense [[-Type] &lt;String&gt;] [[-State] &lt;String&gt;] [[-Summary] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet will retrieve licenses installed on the appliance.  You can use this to get an inventory of what's installed
and what licenses are consumed.

#### PARAMETERS
`-Type [<String>]`

Specify the type of License to retrieve.  Valid options are "HP_ONE_VIEW" or "HP_ONE_VIEW_WO_ILO". 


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

 `-State [<String>]`

Specify the license state to retrieve.  Valid options are "Unlicensed" or "Permanent". 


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

 `-Summary [<SwitchParameter>]`

Generate Summary Report.  If omitted, a detailed report will be generated 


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

_System.Array_

    HP OneView License report or summary.

    

#### RELATED LINKS

* [New-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLicense)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> get-HPOVlicense

</pre></code>
Get installed licenses.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> get-HPOVlicense -summary
Displaying Summary Report

License Name         Available        Consumed        Total   Unlicensed
------------         ---------        --------        -----   ----------
HP OneView                  16              16           32            0


</pre></code>
Get a summary report of licenses

            
            
***
<div align=right><a href="#Top">Top</a></div>

