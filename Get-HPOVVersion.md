
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVVersion

#### SYNOPSIS

Display library component versions.

#### SYNTAX

<pre><code>Get-HPOVVersion [[-ApplianceVer] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre> 

<pre><code>Get-HPOVVersion [[-CheckOnline] &lt;SwitchParameter&gt;] [[-ReleaseNotes] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Display either the HP OneView PowerShell library or appliance version.  Displaying the Appliance version will provide the Major, Minor, full version, and X-API Version information.

#### PARAMETERS

`-ApplianceVer [<SwitchParameter>]`

Aliases [-appliance] 

 Include the appliance version. 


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

 `-CheckOnline [<SwitchParameter>]`

Check for newer library version on Github. 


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

 `-ReleaseNotes [<SwitchParameter>]`

Display the Release Notes of the latest version if newer than what is currently installed. 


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

_System.Collections.SortedList_

The HP OneView PowerShell Library or Appliance version information.


#### RELATED LINKS


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVVersion

</pre>
Get the HP OneView PowerShell library version
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVVersion -appliance
Name                           Value
----                           -----
applMajorVersion               1
applMinorVersion               10
applVersionInfo                1.10.03-103740
applXApiVersion                101
OneViewPowerShellLibrary       1.10.1314


</pre>
Get the HP OneView PowerShell library, Appliance and X-API version information

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVVersion

#### SYNOPSIS

Display library component versions.

#### SYNTAX

<pre><code>Get-HPOVVersion [[-ApplianceVer] &lt;SwitchParameter&gt;] [[-CheckOnline] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Display either the HP OneView PowerShell library or appliance version.  Displaying the Appliance version will provide the Major, Minor, full version, and X-API Version information.

#### PARAMETERS

`-ApplianceVer [<SwitchParameter>]`

Aliases [-appliance] 

 Include the appliance version. 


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

 `-CheckOnline [<SwitchParameter>]`

Check the GitHub repository for an updated version of the library. 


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

      The HP OneView PowerShell Library or Appliance version information.


#### RELATED LINKS


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVVersion

</pre>
Get the HP OneView PowerShell library version
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVVersion -appliance
Name                           Value
   ----                           -----
   applMajorVersion               1
   applMinorVersion               10
   applVersionInfo                1.10.03-103740
   applXApiVersion                101
   OneViewPowerShellLibrary       1.10.1314


</pre>
Get the HP OneView PowerShell library, Appliance and X-API version information

            
            
***
<div align=right><a href="#Top">Top</a></div>


