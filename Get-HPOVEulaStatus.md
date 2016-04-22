<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVEulaStatus

#### SYNOPSIS

Retrieve EULA status.

#### SYNTAX

<pre><code> Get-HPOVEulaStatus [-Appliance] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.

#### PARAMETERS


`-Appliance <String>`

	The FQDN or IP Address of an HPE OneView appliance must be provided. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Boolean**_
 <p> True if the appliance requires the EULA to be accepted, otherwise False.
 <p>
#### RELATED LINKS

* [Set-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVEulaStatus -appliance myappliance.acme.com

</pre>
Get the EULA status from myappliance.acme.com

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVEulaStatus

#### SYNOPSIS

Retrieve EULA status.

#### SYNTAX

<pre><code> Get-HPOVEulaStatus [[-appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.

#### PARAMETERS


`-appliance [<String>]`

	The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt. 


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
_**System.Boolean**_
 <p> True if the appliance requires the EULA to be accepted, otherwise False.
 <p>
#### RELATED LINKS

* [Set-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVEulaStatus -appliance "myappliance.acme.com"

</pre>
Get the EULA status from myappliance.acme.com

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVEulaStatus

#### SYNOPSIS

Retrieve EULA status.

#### SYNTAX

<pre><code> Get-HPOVEulaStatus [[-appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Determine if the EULA for the specified appliance needs to be accepted.  This is typically called during First Time Setup of the appliance.

#### PARAMETERS


`-appliance [<String>]`

	The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt. 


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
_**System.Boolean**_
 <p> True if the appliance requires the EULA to be accepted, otherwise False.
 <p>
#### RELATED LINKS

* [Set-HPOVEulaStatus] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus) 
* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVEulaStatus -appliance "myappliance.acme.com"

</pre>
Get the EULA status from myappliance.acme.com

            
            

***
<div align=right><a href="#Top">Top</a></div>


