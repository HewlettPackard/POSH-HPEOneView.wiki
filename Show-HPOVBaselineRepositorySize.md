<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Show-HPOVBaselineRepositorySize
<p>
Report the current Baseline repository utilization.
### SYNTAX
<p>
<pre><code>Show-HPOVBaselineRepositorySize [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Use this Cmdlet to report the allocated and consumed repository size currently set within an HPE OneView appliance.  This Cmdlet will only report the total and remaining size of the repository.  To get Baseline information, use the Get-HPOVBaseline Cmdlet.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**one. You cannot pipe objects to this cmdlet.**_
<p> 
 one. You cannot pipe objects to this cmdlet.
 <p>### Return Values

_**HPOneView.Appliance.BaselineRepository [System.Management.Automation.PSCustomObject]**_
<p> The appliance repository information.
<p> _**System.Collections.ArrayList &lt;HPOneView.Appliance.BaselineRepository&gt;**_
<p> Collection of multiple appliances repository information.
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

* [Add-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVBaseline)
* [Get-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVBaseline)
* [Restore-HPOVCustomBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restore-HPOVCustomBaseline)
* [Remove-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVBaseline)

<div align=right><a href="#Top">Top</a></div>

