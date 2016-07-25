<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Get-HPOVStorageVolumeTemplate
<p>
Retrieve Storage Volume Template (SVT) resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVStorageVolumeTemplate [-Name] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieve configured Storage Volume Template(s) from the appliance.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
Aliases [-Appliance]

Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s).

Default Value: ${Global:ConnectSessions} | ? Default

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Name &lt;String&gt;<p>
Aliases [-templateName]
The Storage Volume Template name.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> Single Storage Volume Template
<p> _**System.Array**_
<p> Multiple Storage Volume Template
<p> _**The matching Storage Volume Template resource(s).**_
<p> 
 The matching Storage Volume Template resource(s).
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVStorageVolumeTemplate
</pre><p>
Get all available Storage Volume Templates.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVStorageVolumeTemplate -templateName R5SVT-1
</pre><p>
Get the 'R5SVT-1' template.

### Related Links

* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate)
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate)
* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy)
* [Set-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVStorageVolumeTemplatePolicy)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Get-HPOVStorageVolumeTemplate
<p>
Retrieve Storage Volume Template (SVT) resource(s).
### SYNTAX
<p>
<pre><code>Get-HPOVStorageVolumeTemplate[ [-templateName] &lt;templateName&gt;][ [-List] &lt;List&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Retrieve configured Storage Volume Template(s) from the appliance.

### Parameters

-templateName &lt;templateName&gt;<p>
Aliases [-name]
OPTIONAL. The Storage Volume Template name.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -List &lt;List&gt;<p>
OPTIONAL. Display the Storage Volume Templates in a list.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**System.Management.Automation.PSCustomObject**_
<p> Single Storage Volume Template
<p> _**System.Array**_
<p> Multiple Storage Volume Template
<p> _**The matching Storage Volume Template resource(s).**_
<p> 
 The matching Storage Volume Template resource(s).
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVStorageVolumeTemplate
</pre><p>
Get all available Storage Volume Templates.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Get-HPOVStorageVolumeTemplate -templateName R5SVT-1
</pre><p>
Get the 'R5SVT-1' template.

### Related Links

* [New-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVStorageVolumeTemplate)
* [Remove-HPOVStorageVolumeTemplate] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStorageVolumeTemplate)
* [Get-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStorageVolumeTemplatePolicy)
* [Set-HPOVStorageVolumeTemplatePolicy] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVStorageVolumeTemplatePolicy)

<div align=right><a href="#Top">Top</a></div>

