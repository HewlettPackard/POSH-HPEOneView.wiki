<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Add-HPOVBaseline
<p>
Upload new SPP Baseline to appliance firmware repository.
### SYNTAX
<p>
<pre><code>Add-HPOVBaseline [-File] &lt;Object&gt;[ [-Async] &lt;SwitchParameter&gt;] [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This Cmdlet provides the ability to upload a new SPP Baseline into the appliance.  It will return after the upload has completed but before the SPP file has been imported into the firmware repository.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Async &lt;SwitchParameter&gt;<p>
Specify to return asyncronous task after file upload has completed.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -File &lt;Object&gt;<p>
Aliases [-sppFile]

he full path and file name of the SPP file or FileSystemInfo object from Get-ChildItem.  The function returns an error if the file path cannot be validated.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>true (ByValue)</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**System.String**_
<p> The File object FullName.
<p> _**System.IO.FileSystemInfo**_
<p> The File object(s) from Get-ChildItem (GCI).
<p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> The progress of uploading the file to the appliance, and in-progress or completion result.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Add-HPOVBaseline "C:\Users\me\Documents\SPP2012060B.2012_0525.1.iso"
</pre><p>
Upload SPP ISO to the default connected appliance.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> GCI C:\Dir1\baseline1.iso,C:\dir2\baseline2.iso | Add-HPOVBaseline
</pre><p>
"Get the baselines from the specified directory, pass them as System.IO.FileSystemInfo va the pipeline, and upload to the default connected appliance.

### Related Links

* [Get-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVBaseline)
* [Restore-HPOVCustomBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restore-HPOVCustomBaseline)
* [Remove-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVBaseline)
* [Show-HPOVBaselineRepositorySize] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Show-HPOVBaselineRepositorySize)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Add-HPOVBaseline
<p>
Upload new SPP Baseline to appliance firmware repository.
### SYNTAX
<p>
<pre><code>Add-HPOVBaseline [-sppFile] &lt;sppFile&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
This cmdlet provides the ability to upload a new SPP Baseline into the appliance.  It will return after the upload has completed but before the SPP file has been imported into the firmware repository.

### Parameters

-sppFile &lt;sppFile&gt;<p>
The full path and file name of the SPP file.  The function returns an error if the file path cannot be validated.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> The progress of uploading the file to the appliance, and completion result.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Add-HPOVSppFile "C:\Users\me\Documents\SPP2012060B.2012_0525.1.iso"
</pre><p>
Upload SPP ISO into appliance.

### Related Links

* [Get-HPOVSppFile] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSppFile)

<div align=right><a href="#Top">Top</a></div>

