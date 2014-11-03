<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Set-HPOVAlert

#### SYNOPSIS

Change status of an alert.

#### SYNTAX
<pre><code>
Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [[-cleared] &lt;SwitchParameter&gt;] [-active] &lt;SwitchParameter&gt; [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [-cleared] &lt;SwitchParameter&gt; [[-active] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
Alerts can be in one of two administratively controlled states: Active or Cleared.  This CMDLET allows the administrator to change the status of an alert to either Active or Cleared.

In order for an Administrator to change the status of an Alert, the Administrator must be assigned to the respective resource role (Network, Server, Storage, or Infrastructure.)

#### PARAMETERS
`-alert <Object>`

The alert to be cleared.  Can be URI or resource object. 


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

 `-notes [<String>]`

Notes of the action for the alert. 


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

 `-cleared [<SwitchParameter>]`

Change the alert to 'Cleared' status. 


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

 `-active [<SwitchParameter>]`

Change the alert to 'Active' status. 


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

_System.String_

    Alert Name or URI. 
_System.Management.Automation.PSCustomObject_

    Alert resource object (i.e. Get-HPOVAlert).

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    The updated alert.

    

#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVAlertAssignToUser)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11 -cleared

</pre></code>
Clears the alert.
 
<pre><code>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVAlert

</pre></code>


            
            
***
<div align=right><a href="#Top">Top</a></div>

