<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVCommandTrace
<p>
Capture verbose output of a Cmdlet for triage.

### SYNTAX
<p>
<pre><code>Get-HPOVCommandTrace [-ScriptBlock] &lt;ScriptBlock&gt;[ [-Location] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet replaces the Start-HPOVLibraryTrace and Stop-HPOVLibraryTrace Cmdlets.  Using this Cmdlet will inject the -Verbose switch to the Cmdlet within the provided ScriptBlock.  If the -Location parameter is not specified, the current directory will be used to write the capture file.  Using this Cmdlet only supports a single HPOV Cmdlet.  If you have multiple Cmdlets to capture output, you will currently need to supply a ScriptBlock for each Cmdlet call, which will capture their output to seperate files.


### Parameters

-Location &lt;Object&gt;<p>
Use this parameter to immediately return the async task.  By default, the Cmdlet will wait for the task to complete.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ScriptBlock &lt;ScriptBlock&gt;<p>
The Cmdlet and all parameters needed to be captured.  The -Verbose switch is not required and will be added to the embedded Cmdlet call.

<table><tbody><tr><td>Aliases</td><td>Command</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.ScriptBlock**_

 A ScriptBlock containing the Cmdlet and its parameters needed to capture verbose output.




### Return Values

_**System.IO.FileInfo**_

 

The file object of the captured output.




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVCommandTrace -ScriptBlock { Get-HPOVServer -Name Prod* } -Location C:\Capture
</pre>
Capture the output of 'Get-HPOVServer' with its parameters, and save the output to C:\Capture directory.



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
