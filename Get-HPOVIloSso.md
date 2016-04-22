<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVIloSso

#### SYNOPSIS

Generate iLO SSO Token

#### SYNTAX

<pre><code> Get-HPOVIloSso [-Server] &lt;Object&gt; [[-RemoteConsoleOnly] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain an iLO SSO Token URL to authenticate to an iLO.  If the server hardware is unsupported, the resulting URL will not use SSO and the iLO web interface will prompt for credentials. Note, this is not supported on G7/iLO3 or earlier servers.

#### PARAMETERS


`-Server <Object>`

	The Server Hardware resource object from Get-HPOVServer. 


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


`-RemoteConsoleOnly [<SwitchParameter>]`

	Generate an SSO URL Token for accessing the Remote Console. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.ServerHardware [System.Management.Automation.PSCustomObject]**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> SSO Url Object
 <p> _**System.Array**_
 <p> Multiple SSO URL objects.
 <p>
#### RELATED LINKS

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer) 
* [Remove-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServer) 
* [Set-HPOVServerPower] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerPower) 
* [Update-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServer)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $SSOObjects = Get-HPOVServer | Get-HPOVIloSso

</pre>
Generate iLO SSO Objects for all managed server resources.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $SSOObject = Get-HPOVServer 'Enc1, bay 1' | Get-HPOVIloSso

</pre>
Generate iLO SSO Object for the specified managed server resource.

            
            

***
<div align=right><a href="#Top">Top</a></div>


