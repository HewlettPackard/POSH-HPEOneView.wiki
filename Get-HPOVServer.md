<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Get-HPOVServer

#### SYNOPSIS

Retrieve Server Hardware resource(s).

#### SYNTAX
<pre><code>
Get-HPOVServer [[-name] &lt;String&gt;] [[-list] &lt;SwitchParameter&gt;] [[-NoProfile] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Obtain a collection of server hardware resources, or a specific server with the specified name.

#### PARAMETERS
`-name [<String>]`

The name or URI of the server hardware resource to be returned.  All server hardware resources will be returned if omitted. 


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

 `-list [<SwitchParameter>]`

 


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

 `-NoProfile [<SwitchParameter>]`

Optional parameter that can be used with the report parameter to display Servers without a Server Profile assigned. 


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

          Single Server Hardware

    
 
_System.Array_

          Multiple Server Hardware

    

#### RELATED LINKS

* [Add-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/Add-HPOVServer) 
* [Remove-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/Remove-HPOVServer)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $servers = Get-HPOVServer

</pre></code>
Return all the server hardware managed by this appliance.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $serverA = Get-HPOVServer "SvrA"

</pre></code>
Return the server hardware resource with name "SvrA".
 
<pre><code>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVServer -report
Server Name   Serial Number Model       System ROM     iLO Firmware Version  Server Profile Status   Licensing
-----------   ------------- -----       ----------     --------------------  -------------- ------   ---------
172.18.6.15   MXQ1000207    DL360p Gen8 P68 05/05/2011 iLO4 1.30 Jul 02 2013 No Profile     OK       OneView
172.18.6.31   MXQ1020207    DL360p Gen8 P68 05/05/2011 iLO4 1.30 Jul 02 2013 No Profile     OK       OneView
Encl1, bay 1  SGH100X5RN    BL660c Gen8 I32 05/30/2012 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 11 SGH106X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 11     OK       OneView
Encl1, bay 12 SGH107X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 12     OK       OneView
Encl1, bay 13 SGH108X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 13     OK       OneView
Encl1, bay 14 SGH109X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 14     OK       OneView
Encl1, bay 15 SGH110X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 15     OK       OneView
Encl1, bay 16 SGH111X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 Profile 16     OK       OneView
Encl1, bay 2  SGH101X5RN    BL660c Gen8 I32 05/30/2012 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 3  SGH100X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 test 2         OK       OneView
Encl1, bay 4  SGH101X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 5  SGH102X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 6  SGH103X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 7  SGH104X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView
Encl1, bay 8  SGH105X8RN    BL460c Gen8 I27 09/30/2011 iLO4 1.30 Jul 02 2013 No Profile     Disabled OneView


</pre></code>
Display a summary report about managed server devices.

            
            
***
<div align=right><a href="#Top">Top</a></div>

