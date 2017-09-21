<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Set-HPOVServerPower
<p>
[DEPRECATED] Set the power state of a server.

### SYNTAX
<p>
<pre><code>Set-HPOVServerPower [-Server] &lt;Object&gt; [-State] &lt;String&gt; [-powerControl] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet is now deprecated.  Please use the Start-HPOVServer, Stop-HPOVServer or Restart-HPOVServer Cmdlets.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-appliance]
The name of the appliance or list of appliances to execute the command against.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Server &lt;Object&gt;<p>
Aliases [-name, -uri, -serverUri]

The server object, URI or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td>name, uri, serverUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Optional power state.  Default is On, other option is Off

<table><tbody><tr><td>Aliases</td><td>PowerState</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>On</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -powerControl &lt;String&gt;<p>
Optional setting to control the virtual power button.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>MomentaryPress</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None**_

 
 None
 



### Return Values

_**None**_

 


 None




### Examples


### Related Links

* [Start-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVServer)
* [Stop-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer)
* [Restart-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Set-HPOVServerPower
<p>
[DEPRECATED] Set the power state of a server.

### SYNTAX
<p>
<pre><code>Set-HPOVServerPower [-Server] &lt;Object&gt; [-State] &lt;String&gt; [-powerControl] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet is now deprecated.  Please use the Start-HPOVServer, Stop-HPOVServer or Restart-HPOVServer Cmdlets.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-appliance]
The name of the appliance or list of appliances to execute the command against.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Server &lt;Object&gt;<p>
Aliases [-name, -uri, -serverUri]

The server object, URI or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td>name, uri, serverUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -State &lt;String&gt;<p>
Optional power state.  Default is On, other option is Off

<table><tbody><tr><td>Aliases</td><td>PowerState</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>On</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -powerControl &lt;String&gt;<p>
Optional setting to control the virtual power button.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>MomentaryPress</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None**_

 
 None
 



### Return Values

_**None**_

 


 None




### Examples


### Related Links

* [Start-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVServer)
* [Stop-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVServer)
* [Restart-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restart-HPOVServer)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Set-HPOVServerPower
<p>
Set the power state of a server.

### SYNTAX
<p>
<pre><code>Set-HPOVServerPower [-Server] &lt;Object&gt; [-PowerState] &lt;String&gt; [-PowerControl] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt;[ [-WhatIf] &lt;SwitchParameter&gt;][ [-Confirm] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
[Deprecated] Please note this Cmdlet is being deprecated for in favor of Start-HPOVServer, Stop-HPOVServer and Restart-HPOVServer Cmdlets.  Please update your scripts accordingly.

Set the power state of the server using the virtual power button.


### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used.

Default Value: ${Global:ConnectSessions} | ? Default


[Object]$ApplianceConnection = (${Global:ConnectedSessions} | ? Default)

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>true (ByPropertyName)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Confirm &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>cf</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerControl &lt;String&gt;<p>
Optional setting to control the virtual power button.  Default is MomentaryPress, other options are PressAndHold, ColdBoot and Reset
        
Current state powerState powerControl       Result
------------- ---------- ------------       ------
On            On         MomentaryPress     Exception: cannot achieve desired power state via the specified power control
On            On         PressAndHold       Exception: cannot achieve desired power state via the specified power control
On            On         ColdBoot           OK
On            On         Reset              OK
On            Off        MomentaryPress     OK (just have to assume that there�s an OS on the server and it will power off the server someday�)
On            Off        PressAndHold       OK
On            Off        ColdBoot           Exception: cannot achieve desired power state via the specified power control
On            Off        Reset              Exception: cannot achieve desired power state via the specified power control
Off           On         MomentaryPress     OK
Off           On         PressAndHold       Exception: cannot achieve desired power state via the specified power control
Off           On         ColdBoot           Exception: cannot achieve desired power state via the specified power control
Off           On         Reset              Exception: cannot achieve desired power state via the specified power control
Off           Off        MomentaryPress     Exception: cannot achieve desired power state via the specified power control
Off           Off        PressAndHold       Exception: cannot achieve desired power state via the specified power control
Off           Off        ColdBoot           Exception: cannot achieve desired power state via the specified power control
Off           Off        Reset              Exception: cannot achieve desired power state via the specified power control

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>MomentaryPress</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -PowerState &lt;String&gt;<p>
Optional power state.  Default is On, other option is Off

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>On</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Server &lt;Object&gt;<p>
Aliases [-name, -uri, -serverUri]
The server object, URI or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td>name, uri, serverUri</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -WhatIf &lt;SwitchParameter&gt;<p>


<table><tbody><tr><td>Aliases</td><td>wi</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_

 Server Hardware Name


 _**System.Management.Automation.PSCustomObject**_

 Server Hardware Resource


 _**System.Management.Automation.PSCustomObject**_

 Server Profile Resource




### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_

 

Async task that tracks the power state change




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower | Wait-HPOVTaskComplete
</pre>
Power on the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower -powerState off -powerControl PressAndHold
</pre>
Power off the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $task = Get-HPOVServerProfile "Profile1" -ApplianceConnection "MyAppliance.domain.com" | Set-HPOVServerPower -powerState On -powerControl MomentaryPress
</pre>
Power on the specific server hardware by using the Server Profile object.



### Related Links

* [Get-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Get-HPOVServerProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServerProfile)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Set-HPOVServerPower
<p>
Set the power state of a server.

### SYNTAX
<p>
<pre><code>Set-HPOVServerPower [-server] &lt;server&gt;[ [-powerState] &lt;powerState&gt;][ [-powerControl] &lt;powerControl&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Set the power state of the server using the virtual power button.


### Parameters

-server &lt;server&gt;<p>
Aliases [-name, -uri, -serverUri]
The server object, URI or Name, or can be a Server Profile object.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -powerState &lt;powerState&gt;<p>
Optional power state.  Default is On, other option is Off

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>On</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -powerControl &lt;powerControl&gt;<p>
Optional setting to control the virtual power button.  Default is MomentaryPress, other options are PressAndHold, ColdBoot and Reset

Current state powerState powerControl       Result
------------- ---------- ------------       ------
On            On         MomentaryPress     Exception: cannot achieve desired power state via the specified power control
On            On         PressAndHold       Exception: cannot achieve desired power state via the specified power control
On            On         ColdBoot           OK
On            On         Reset              OK
On            Off        MomentaryPress     OK (just have to assume that there’s an OS on the server and it will power off the server someday…)
On            Off        PressAndHold       OK
On            Off        ColdBoot           Exception: cannot achieve desired power state via the specified power control
On            Off        Reset              Exception: cannot achieve desired power state via the specified power control
Off           On         MomentaryPress     OK
Off           On         PressAndHold       Exception: cannot achieve desired power state via the specified power control
Off           On         ColdBoot           Exception: cannot achieve desired power state via the specified power control
Off           On         Reset              Exception: cannot achieve desired power state via the specified power control
Off           Off        MomentaryPress     Exception: cannot achieve desired power state via the specified power control
Off           Off        PressAndHold       Exception: cannot achieve desired power state via the specified power control
Off           Off        ColdBoot           Exception: cannot achieve desired power state via the specified power control
Off           Off        Reset              Exception: cannot achieve desired power state via the specified power control

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>MomentaryPress</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.String**_
 Server Hardware Name
 _**System.Management.Automation.PSCustomObject**_
 Server Hardware Resource


### Return Values

_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 
Async task that tracks the power state change



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower
</pre>
Power on the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVServer "Encl1, Bay 1" | Set-HPOVServerPower -powerState off -powerControl PressAndHold
</pre>
Power off the specific server device by passing the Server Object via pipeline to Set-HPOVServerPower.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $pro = Get-HPOVProfile "Profile1"
PS C:\> Set-HPOVServerPower -serverUri $pro.configuration.assignedToServerUri -powerState On -powerControl MomentaryPress

</pre>
Power on the specific server hardware by using the Server Profiles assignedToServerUri property.



### Related Links

* [Get-HPOVServer](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVServer)
* [Get-HPOVProfile](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVProfile)


***
<div align=right><a href="#Top">Top</a></div>
