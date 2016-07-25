<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Get-HPOVIloSso
<p>
Generate iLO SSO Token
### SYNTAX
<p>
<pre><code>Get-HPOVIloSso [-Server] &lt;Object&gt;[ [-RemoteConsoleOnly] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Obtain an iLO SSO Token URL to authenticate to an iLO.  If the server hardware is unsupported, the resulting URL will not use SSO and the iLO web interface will prompt for credentials. Note, this is not supported on G7/iLO3 or earlier servers.

### Parameters

-RemoteConsoleOnly &lt;SwitchParameter&gt;<p>
Generate an SSO URL Token for accessing the Remote Console.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Server &lt;Object&gt;<p>
The Server Hardware resource object from Get-HPOVServer.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**HPOneView.ServerHardware [System.Management.Automation.PSCustomObject]**_
<p> 
 HPOneView.ServerHardware [System.Management.Automation.PSCustomObject]
 <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> SSO Url Object
<p> _**System.Array**_
<p> Multiple SSO URL objects.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $SSOObjects = Get-HPOVServer | Get-HPOVIloSso
</pre><p>
Generate iLO SSO Objects for all managed server resources.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> $SSOObject = Get-HPOVServer 'Enc1, bay 1' | Get-HPOVIloSso
</pre><p>
Generate iLO SSO Object for the specified managed server resource.

### Related Links

* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVServer)
* [Remove-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVServer)
* [Set-HPOVServerPower] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVServerPower)
* [Update-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVServer)

<div align=right><a href="#Top">Top</a></div>

