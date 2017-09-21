<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Start-HPOVLibraryTrace
<p>
Start an HPOV Library Verbose Trace.

### SYNTAX
<p>
<pre><code>Start-HPOVLibraryTrace [-Location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Use the Stop-HPOVLibraryTrace to complete the verbose trace capture.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE.


### Parameters

-Location &lt;String&gt;<p>
Specify the directory where the .trace file will be created.  A file with the following format will be created:

	'{Date}_HPOV__transcript.trace', where date is derived from `Get-Date -UFormat %y%m%d%H%M`

Default Value: (PWD).Path

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**None.**_

 


 None



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Start-HPOVLibraryTrace C:\Temp
</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.



### Related Links

* [Stop-HPOVLibraryTrace](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Start-HPOVLibraryTrace
<p>
Start an HPOV Library Verbose Trace.

### SYNTAX
<p>
<pre><code>Start-HPOVLibraryTrace [-Location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Use the Stop-HPOVLibraryTrace to complete the verbose trace capture.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE.


### Parameters

-Location &lt;String&gt;<p>
Specify the directory where the .trace file will be created.  A file with the following format will be created:

	'{Date}_HPOV__transcript.trace', where date is derived from `Get-Date -UFormat %y%m%d%H%M`

Default Value: (PWD).Path

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**None.**_

 


 None



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Start-HPOVLibraryTrace C:\Temp
</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.



### Related Links

* [Stop-HPOVLibraryTrace](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Start-HPOVLibraryTrace
<p>
Start an HPOV Library Verbose Trace.

### SYNTAX
<p>
<pre><code>Start-HPOVLibraryTrace [-Location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Use the Stop-HPOVLibraryTrace to complete the verbose trace capture.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE.


### Parameters

-Location &lt;String&gt;<p>
Specify the directory where the .trace file will be created.  A file with the following format will be created:

	'{Date}_HPOV__transcript.trace', where date is derived from `Get-Date -UFormat %y%m%d%H%M`

Default Value: (PWD).Path

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**None.**_

 



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Start-HPOVLibraryTrace C:\Temp
</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.



### Related Links

* [Stop-HPOVLibraryTrace](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)


***
<div align=right><a href="#Top">Top</a></div>
