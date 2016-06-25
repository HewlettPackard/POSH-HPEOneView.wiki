<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVRemoteSyslog

#### SYNOPSIS

Configure remote syslog.

#### SYNTAX

<pre><code> Set-HPOVRemoteSyslog [-Destination] &lt;IPAddress&gt; [[-Port] &lt;Int32&gt;] [[-SendTestMessage] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

The remoteSyslog API provides the ability to configure remote logging on devices managed by OneView.  This Cmdlet handles setting or updating the remote syslog configuration.  Only a single destination can be set.  When configured, the HPE OneView appliance will deploy the SysLog settings to managed resources automatically.

#### PARAMETERS


`-Destination <IPAddress>`

	Destination IPv4 Address of the Remote SysLog. 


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


`-Port [<Int32>]`

	The destination TCP port. 

  
 Default value: 514 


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
<td>514 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-SendTestMessage [<SwitchParameter>]`

	Use to generate a syslog test message after the managed endpoint has finished configuring. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectSessions} 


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
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource {System.Management.Automation.PSCustomObject}**_
 <p> 
 If successful, returns Appliance Async Task object to monitor.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> 
 Collection of Appliance Async Task objects to monitor.
 <p>
#### RELATED LINKS

* [Get-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVRemoteSyslog) 
* [Enable-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVRemoteSyslog) 
* [Disable-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVRemoteSyslog) 
* [Wait-HPOVTaskComplete] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVRemoteSyslog -Destination 10.150.20.1 -SendTestMessage | Wait-HPOVTaskComplete

</pre>
Set the remote syslog to the provided destination, using the default destination TCP port, and send a test message for all connected appliances.

            
            

***
<div align=right><a href="#Top">Top</a></div>


