<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Start-HPOVServer

#### SYNOPSIS

Power on Server Resource.

#### SYNTAX

<pre><code> Start-HPOVServer [-Server] &lt;Object&gt; [[-Async] &lt;SwitchParameter&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Start the power state of the server using the virtual power button.

#### PARAMETERS


`-Server <Object>`

	A Server hardware or Server Profile resource object. 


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


`-Async [<SwitchParameter>]`

	Return Async task object and do not wait for task to complete.  By default, the Cmdlet will wait for the task to complete. 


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

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.ServerHardware [System.Management.Automation.PSCustomObject]**_
 <p> Server Hardware Resource
 <p> _**HPOneView.ServerProfile [System.Management.Automation.PSCustomObject]**_
 <p> Server Profile Resource
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task that tracks the power state change
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> Multiple Async tasks.
 <p>
#### RELATED LINKS

* [Stop-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer) 
* [Restart-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer) 
* [Get-HPOVServer] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer) 
* [Get-HPOVServerProfile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Start-HPOVServer

</pre>
Power on the specific server device by passing the Server Object via pipeline.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer "Encl1, *" | Start-HPOVServer -Asyc

</pre>
Power on the server devices found by passing the Server Object via pipeline, and return the async task immediately.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVServerProfile "MyWebServer 1" | Start-HPOVServer

</pre>
Power on the specific server device by passing the Server Profile Object via pipeline.

            
            

***
<div align=right><a href="#Top">Top</a></div>


