<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVCustomBaseline

#### SYNOPSIS

Create Custom Baseline from Hotfixes and Source Baseline.

#### SYNTAX

<pre><code> New-HPOVCustomBaseline [-SourceBaseline] &lt;Object&gt; [-Hotfixes] &lt;Array&gt; [-BaselineName] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

HPE ProLiant Hotfixes are released out of the main SPP release cycle.  Administrators can use HPSUM external to HPE OneView to create a custom baseline, but then need to upload to the appliance.  Hotfixes can be directly uploaded to an HPE OneView 2.0 Appliance, with the ability to create a Custom Baseline by using a source Baseline (which must exist in the Baseline Repository) and specified Hotfix(s).

#### PARAMETERS


`-SourceBaseline <Object>`

	An existing Baseline within the HPE OneView Baseline Repository. 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-Hotfixes <Array>`

	Array of Hotfix filenames, or Component name.   

 	 
 Example: @(cp111111.exe,cp222222.scexe,cp333333.exe,cp444444.scexe) 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-BaselineName <String>`

	The final custom Baseline name. 

  
 Example: custom_SPPGen9Snap3_2015_0327_82 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td>true</td></tr>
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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
_**HPOneView.Appliance.Baseline [System.Management.Automation.PSCustomObject]**_
 <p> Source HPE OneView Baseline from Get-HPOVBaseline
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> The progress of in-progress or completion result.
 <p>
#### RELATED LINKS

* [Add-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVBaseline) 
* [Get-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVBaseline) 
* [Restore-HPOVCustomBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Restore-HPOVCustomBaseline) 
* [Remove-HPOVBaseline] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVBaseline)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> cp111111.exe,cp222222.scexe,cp333333.exe,cp444444.scexe | % { Add-HPOVBaseline $_ }
PS C:\> Get-HPOVBaseline -BaselineName 'MyBaseline' | New-HPOVCustomBaseline -Hotfixes cp111111.exe,cp222222.scexe,cp333333.exe,cp444444.scexe -BaselineName 'MyNewBaseline_20160222'


</pre>
Upload hotfixes to appliance, then create a new custom baseline from the 'MyBaseline' baseline.

            
            

***
<div align=right><a href="#Top">Top</a></div>


