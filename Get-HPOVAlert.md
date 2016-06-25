<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVAlert

#### SYNOPSIS

List alerts logged.

#### SYNTAX

<pre><code> Get-HPOVAlert [[-Resource] &lt;Object&gt;] [[-Severity] &lt;String&gt;] [[-HealthCategory] &lt;String&gt;] [[-AssignedToUser] &lt;String&gt;] [[-AlertState] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVAlert [[-Resource] &lt;Object&gt;] [[-Severity] &lt;String&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain all the alerts for the specified resource and/or with the specified severity.

#### PARAMETERS


`-Resource [<Object>]`

	Alerts for the specified resource will be returned. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Severity [<String>]`

	Alerts with given severity will be returned.  Allowed severity values are: 

  
 * Unknown 
 * Ok 
 * Disabled 
 * Warning 
 * Critical 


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


`-HealthCategory [<String>]`

	Alerts with given health category will be returned.  Allowed health category values are:  

  
 * Appliance 
 * DeviceBay 
 * Enclosure 
 * Fan 
 * Firmware 
 * Host 
 * Instance 
 * InterconnectBay 
 * LogicalSwitch 
 * Logs 
 * ManagementProcessor 
 * Memory 
 * Network 
 * Operational 
 * Power 
 * Processor 
 * RemoteSupport 
 * Storage 
 * Thermal 
 * Unknown 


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


`-AssignedToUser [<String>]`

	Alerts assigned to the given user will be returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-AlertState [<String>]`

	Alerts with given alert state will be returned.  State values include Active and Cleared 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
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
_**System.String**_
 <p> Resource URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Resource object (i.e. Get-HPOVServer).
 <p>

#### OUTPUTS
_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
 <p> Singel HPE OneView Alert.
 <p> _**System.Array**_
 <p> Collection of HPE OneView Alerts.
 <p>
#### RELATED LINKS

* [Clear-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Clear-HPOVAlert)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $alerts = Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer 'Encl1, Bay 2' | Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts for server 'Encl1, Bay 2'.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVServerProfile 'Profile 1' | Get-HPOVAlert

</pre>
Return all the alerts for server profile 'Profile 1'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert

</pre>
Get all alerts for 'Encl1, interconnect 2' interconnect module.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert -severity Critical

</pre>
Get 'critical' severity alerts for 'Encl1, interconnect 2' interconnect module.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVAlert

#### SYNOPSIS

List alerts logged.

#### SYNTAX

<pre><code> Get-HPOVAlert [[-resource] &lt;Object&gt;] [[-severity] &lt;String&gt;] [[-healthCategory] &lt;String&gt;] [[-assignedToUser] &lt;String&gt;] [[-alertState] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVAlert [[-resource] &lt;Object&gt;] [[-severity] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain all the alerts for the specified resource and/or with the specified severity.

#### PARAMETERS


`-resource [<Object>]`

	Aliases [-resourceUri] 

 Alerts for the specified resource will be returned. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-severity [<String>]`

	Alerts with given severity will be returned.  Allowed severity values are: 

  
 * Unknown 
 * Ok 
 * Disabled 
 * Warning 
 * Critical 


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


`-healthCategory [<String>]`

	Alerts with given health category will be returned.  Allowed health category values are:  

  
 * Appliance 
 * DeviceBay 
 * Enclosure 
 * Fan 
 * Firmware 
 * Host 
 * Instance 
 * InterconnectBay 
 * LogicalSwitch 
 * Logs 
 * ManagementProcessor 
 * Memory 
 * Network 
 * Operational 
 * Power 
 * Processor 
 * RemoteSupport 
 * Storage 
 * Thermal 
 * Unknown 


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


`-assignedToUser [<String>]`

	Alerts assigned to the given user will be returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-alertState [<String>]`

	Alerts with given alert state will be returned.  State values include Active and Cleared 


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
<td>5</td></tr>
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
_**System.String**_
 <p> Resource URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Resource object (i.e. Get-HPOVServer).
 <p>

#### OUTPUTS
_**HPOneView.Alert [System.Management.Automation.PSCustomObject]**_
 <p> Singel HP OneView Alert.
 <p> _**System.Array**_
 <p> Collection of HP OneView Alerts.
 <p>
#### RELATED LINKS

* [Clear-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Clear-HPOVAlert)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $alerts = Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer 'Encl1, Bay 2' | Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts for server 'Encl1, Bay 2'.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVProfile 'Profile 1' | Get-HPOVAlert

</pre>
Return all the alerts for server profile 'Profile 1'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert

</pre>
Get all alerts for 'Encl1, interconnect 2' interconnect module.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert -severity Critical

</pre>
Get 'critical' severity alerts for 'Encl1, interconnect 2' interconnect module.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVAlert

#### SYNOPSIS

List alerts logged.

#### SYNTAX

<pre><code> Get-HPOVAlert [[-resource] &lt;Object&gt;] [[-severity] &lt;String&gt;] [[-healthCategory] &lt;String&gt;] [[-assignedToUser] &lt;String&gt;] [[-alertState] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Get-HPOVAlert [[-resource] &lt;Object&gt;] [[-severity] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain all the alerts for the specified resource and/or with the specified severity.

#### PARAMETERS


`-resource [<Object>]`

	Aliases [-resourceUri] 

 Alerts for the specified resource will be returned. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-severity [<String>]`

	Alerts with given severity will be returned.  Allowed severity values are: 

  
 * Unknown 
 * Ok 
 * Disabled 
 * Warning 
 * Critical 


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


`-healthCategory [<String>]`

	Alerts with given health category will be returned.  Allowed health category values are:  

  
 * Appliance 
 * DeviceBay 
 * Enclosure 
 * Fan 
 * Firmware 
 * Host 
 * Instance 
 * InterconnectBay 
 * LogicalSwitch 
 * Logs 
 * ManagementProcessor 
 * Memory 
 * Network 
 * Operational 
 * Power 
 * Processor 
 * RemoteSupport 
 * Storage 
 * Thermal 
 * Unknown 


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


`-assignedToUser [<String>]`

	Alerts assigned to the given user will be returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-alertState [<String>]`

	Alerts with given alert state will be returned.  State values include Active and Cleared 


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
<td>5</td></tr>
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
_**System.String**_
 <p> Resource URI.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Resource object (i.e. Get-HPOVServer).
 <p>

#### OUTPUTS
_**System.Array**_
 <p> The matching alerts.
 <p>
#### RELATED LINKS

* [Clear-HPOVAlert] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Clear-HPOVAlert)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $alerts = Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVServer 'Encl1, Bay 2' | Get-HPOVAlert -severity CRITICAL

</pre>
Return all the critical alerts for server 'Encl1, Bay 2'.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVProfile 'Profile 1' | Get-HPOVAlert

</pre>
Return all the alerts for server profile 'Profile 1'.
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert

</pre>
Get all alerts for 'Encl1, interconnect 2' interconnect module.
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, interconnect 2" | Get-HPOVAlert -severity Critical

</pre>
Get 'critical' severity alerts for 'Encl1, interconnect 2' interconnect module.

            
            

***
<div align=right><a href="#Top">Top</a></div>


