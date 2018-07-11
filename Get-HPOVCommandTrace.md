<a name="top"></a>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <h4><a href="#4.00">Library Version 4.00</a></h4>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <a name="4.10"></a>

### <u>HPE OneView 4.10 Library</u>

## Get-HPOVCommandTrace
<p>
Start an HPOV Library Verbose Trace.

### SYNTAX
<p>
<pre><code>Get-HPOVCommandTrace [-ScriptBlock] &lt;ScriptBlock&gt; [-Location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE, unless using PowerShell v5 or newer.


### Parameters

-Location &lt;String&gt;<p>
Specify the directory where the output file will be created.  A file with the following format will be created:

	"{Date}_HPOV_transcript.log", where date is derived from `Get-Date -UFormat %y%m%d%H%M`

Default Value: (PWD).Path

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ScriptBlock &lt;ScriptBlock&gt;<p>
The command within a ScriptBlock to execute.  The Cmdlet will add the -Verbose switch end of the command.

<table><tbody><tr><td>Aliases</td><td>Command</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.ScriptBlock**_

 ScriptBlock of the command or commands to generate verbose output for.



### Return Values

_**System.IO.FileInfo**_

 

FileInfo object where the "{Date}_HPOV_transcript.log" file is generated.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVCommandTrace C:\Temp
</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.



### Related Links

* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)
* [Disconnect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)
* [New-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVResource)
* [Remove-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVResource)
* [Send-HPOVRequest](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)
* [Set-HPOVApplianceDefaultConnection](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVApplianceDefaultConnection)
* [Set-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVEulaStatus)
* [Set-HPOVInitialPassword](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVInitialPassword)
* [Set-HPOVResource](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVResource)
* [Wait-HPOVApplianceStart](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVApplianceStart)
* [Wait-HPOVTaskComplete](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskComplete)
* [Wait-HPOVTaskStart](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Wait-HPOVTaskStart)
* [Invoke-HPOVWebBrowser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Invoke-HPOVWebBrowser)
* [Show-HPOVActiveUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVActiveUser)
* [Pop-HPOVAppliancePermission](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Pop-HPOVAppliancePermission)
* [Push-HPOVAppliancePermission](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Push-HPOVAppliancePermission)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="4.00"></a>

### <u>HPE OneView 4.00 Library</u>

## Get-HPOVCommandTrace
<p>
Start an HPOV Library Verbose Trace.

### SYNTAX
<p>
<pre><code>Get-HPOVCommandTrace [-ScriptBlock] &lt;ScriptBlock&gt; [-Location] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE, unless using PowerShell v5 or newer.


### Parameters

-Location &lt;String&gt;<p>
Specify the directory where the output file will be created.  A file with the following format will be created:

	'{Date}_HPOV_transcript.log', where date is derived from `Get-Date -UFormat %y%m%d%H%M`

Default Value: (PWD).Path

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td>(pwd).path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -ScriptBlock &lt;ScriptBlock&gt;<p>
The command within a ScriptBlock to execute.  The Cmdlet will add the -Verbose switch end of the command.

<table><tbody><tr><td>Aliases</td><td>Command</td></tr><tr><td>Required?</td><td>True</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**System.Management.Automation.ScriptBlock**_

 ScriptBlock of the command or commands to generate verbose output for.



### Return Values

_**System.IO.FileInfo**_

 

FileInfo object where the '{Date}_HPOV_transcript.log' file is generated.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVCommandTrace C:\Temp
</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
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
