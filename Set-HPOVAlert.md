<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVAlert

#### SYNOPSIS

Change status of an alert.

#### SYNTAX

<pre><code> Set-HPOVAlert [-Alert] &lt;Object&gt; [[-AssignToUser] &lt;String&gt;] [[-Notes] &lt;String&gt;] [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVAlert [-Alert] &lt;Object&gt; [-Active] &lt;SwitchParameter&gt; [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVAlert [-Alert] &lt;Object&gt; [-Cleared] &lt;SwitchParameter&gt; [-ApplianceConnection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Alerts can be in one of two administratively controlled states: Active or Cleared.  This Cmdlet allows the administrator to change the status of an alert to either Active or Cleared.

In order for an Administrator to change the status of an Alert, the Administrator must be assigned to the respective resource role (Network, Server, Storage, or Infrastructure.)

#### PARAMETERS


`-Alert <Object>`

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


`-AssignToUser [<String>]`

	The users name in String value to assign the alert to.  The user name does not require, nor is mapped to, a local user account. 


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


`-Notes [<String>]`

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
<td>3</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Cleared <SwitchParameter>`

	Change the alert to 'Cleared' status. 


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


`-Active <SwitchParameter>`

	Change the alert to 'Active' status. 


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


`-ApplianceConnection <Object>`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
<td>named</td></tr>
<tr>
<td>Default value</td>
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**System.String**_
 <p> Alert Name or URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Alert resource object (i.e. Get-HPOVAlert).
 <p>

#### OUTPUTS
_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
 <p> The updated alert.
 <p> _**System.Collections.ArrayLIst <HPOneView.Alert>**_
 <p> Multiple updated alert resources.
 <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVAlert -AlertState Active | Set-HPOVAlert -Cleared

</pre>
Get all alerts in an 'Active' state, and set their state to 'Cleared'.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Set-HPOVAlert

#### SYNOPSIS

Change status of an alert.

#### SYNTAX

<pre><code> Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [[-cleared] &lt;SwitchParameter&gt;] [-active] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [-cleared] &lt;SwitchParameter&gt; [[-active] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**System.String**_
 <p> Alert Name or URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Alert resource object (i.e. Get-HPOVAlert).
 <p>

#### OUTPUTS
_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
 <p> The updated alert.
 <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11 -cleared

</pre>
Clears the alert.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVAlert

</pre>


            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Set-HPOVAlert

#### SYNOPSIS

Change status of an alert.

#### SYNTAX

<pre><code> Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [[-cleared] &lt;SwitchParameter&gt;] [-active] &lt;SwitchParameter&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Set-HPOVAlert [-alert] &lt;Object&gt; [[-notes] &lt;String&gt;] [-cleared] &lt;SwitchParameter&gt; [[-active] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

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
_**System.String**_
 <p> Alert Name or URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Alert resource object (i.e. Get-HPOVAlert).
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The updated alert.
 <p>
#### RELATED LINKS

* [Get-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert) 
* [Set-HPOVAlertAssignToUser] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Clear-HPOVAlert /rest/alerts/11 -cleared

</pre>
Clears the alert.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $Profile1Alerts = Get-HPOVProfile 'Profile 1' | Get-HPOVAlert -severity Critical

</pre>
PS C:\>

            
            

***
<div align=right><a href="#Top">Top</a></div>


