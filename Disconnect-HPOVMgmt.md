<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Disconnect-HPOVMgmt
<p>
Disconnect from the appliance.

### SYNTAX
<p>
<pre><code>Disconnect-HPOVMgmt [-Hostname] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet disconnects the specified or all HPE OneView appliance session(s).


### Parameters

-Hostname &lt;Object&gt;<p>
The destination appliance to process the request.  When specifying a Value, either the Name or ConnectionID attribute of a valid HPOneView.Appliance.Connection object, or a valid HPOneView.Appliance.Connection object within the Global $ConnectedSessions variable.  If no match is found, or no HPOneView.Appliance.Connection objects exist, an error will be thrown.

Default Value: All valid Appliance Connections within $Global:ConnectedSessions

<table><tbody><tr><td>Aliases</td><td>Appliance, ApplianceSession</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>[System.Collections.ArrayList]${Global:ConnectedSessions}.Clone()</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**None.**_
 



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance.domain.com
PS C:\> Disconnect-HPOVMgmt -Hostname $Connection1

</pre>
Disconnect from the specific appliance session.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Disconnect-HPOVMgmt -Hostname 1
</pre>
Disconnect ConnectionID 1 appliance session.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $ConnectedSessions | Disconnect-HPOVMgmt
</pre>
Disconnect all appliance sessions.



### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Disconnect-HPOVMgmt
<p>
Disconnect from the appliance.

### SYNTAX
<p>
<pre><code>Disconnect-HPOVMgmt [-Hostname] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet disconnects the specified or all HPE OneView appliance session(s).


### Parameters

-Hostname &lt;Object&gt;<p>
The destination appliance to process the request.  When specifying a Value, either the Name or ConnectionID attribute of a valid HPOneView.Appliance.Connection object, or a valid HPOneView.Appliance.Connection object within the Global $ConnectedSessions variable.  If no match is found, or no HPOneView.Appliance.Connection objects exist, an error will be thrown.

Default Value: All valid Appliance Connections within $Global:ConnectedSessions

<table><tbody><tr><td>Aliases</td><td>Appliance, ApplianceSession</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>[System.Collections.ArrayList]${Global:ConnectedSessions}.Clone()</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**None.**_
 



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance.domain.com
PS C:\> Disconnect-HPOVMgmt -Hostname $Connection1

</pre>
Disconnect from the specific appliance session.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Disconnect-HPOVMgmt -Hostname 1
</pre>
Disconnect ConnectionID 1 appliance session.


 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> $ConnectedSessions | Disconnect-HPOVMgmt
</pre>
Disconnect all appliance sessions.



### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Disconnect-HPOVMgmt
<p>
Disconnect from the appliance.

### SYNTAX
<p>
<pre><code>Disconnect-HPOVMgmt [-Hostname] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet disconnects the specified or all HPE OneView appliance session(s).


### Parameters

-Hostname &lt;Object&gt;<p>
The destination appliance to process the request.  When specifying a Value, it must match the HostName attribute of a valid HPOneView.Appliance.Connection object within the Global $ConnectedSessions variable.  If no match is found, or no HPOneView.Appliance.Connection objects exist, an error will be thrown.

Default Value: All valid Appliance Connections within $Global:ConnectedSessions

<table><tbody><tr><td>Aliases</td><td>Appliance, ApplianceSession</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>[System.Collections.ArrayList]${Global:ConnectedSessions}.Clone()</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_
 


### Return Values

_**None.**_
 


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance.domain.com
PS C:\> Disconnect-HPOVMgmt $Connection1

</pre>
Disconnect from the specific appliance session.


 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Disconnect-HPOVMgmt
</pre>
Disconnect all appliance sessions.



### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Disconnect-HPOVMgmt
<p>
Disconnect from the appliance.

### SYNTAX
<p>
<pre><code>Disconnect-HPOVMgmt [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This cmdlet disconnects the session to the HP OneView appliance.


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**None.**_
 


### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Disconnect-HPOVMgmt
</pre>
Disconnect from the appliance.



### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
