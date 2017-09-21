<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Clear-HPOVAlert
<p>
[DEPRECATED] Clear an Alert status.

### SYNTAX
<p>
<pre><code>Clear-HPOVAlert [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
DEPRECATED as of 2.0.  Please use Set-HPOVAlert


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 



### Return Values

_**None**_

 





### Examples


### Related Links

* [Get-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlert)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Clear-HPOVAlert
<p>
[DEPRECATED] Clear an Alert status.

### SYNTAX
<p>
<pre><code>Clear-HPOVAlert [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
DEPRECATED as of 2.0.  Please use Set-HPOVAlert


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 



### Return Values

_**None**_

 





### Examples


### Related Links

* [Get-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlert)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Clear-HPOVAlert
<p>
[DEPRECATED] Clear an Alert status.

### SYNTAX
<p>
<pre><code>Clear-HPOVAlert [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
DEPRECATED as of 2.0.  Please use Set-HPOVAlert


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 



### Return Values

_**None**_

 





### Examples


### Related Links

* [Get-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlert)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Clear-HPOVAlert
<p>
Clear an alert.

### SYNTAX
<p>
<pre><code>Clear-HPOVAlert [-alertUri] &lt;alertUri&gt;[ [-cleared] &lt;cleared&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Clear the specifed alert


### Parameters

-alertUri &lt;alertUri&gt;<p>
The alert to be cleared

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -cleared &lt;cleared&gt;<p>
This parameter is being deprecated.  Please use 'Set-HPOVAlert' to modify an Alerts State.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td>True</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
The updated alert.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Clear-HPOVAlert /rest/alerts/11
</pre>
Clears the alert.



### Related Links

* [Get-HPOVAlert](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAlert)
* [Set-HPOVAlertAssignToUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVAlertAssignToUser)


***
<div align=right><a href="#Top">Top</a></div>
