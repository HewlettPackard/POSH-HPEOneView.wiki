<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVApplianceDateTime

#### SYNOPSIS

Updates the configuration parameters for the primary network interface on the appliance.

#### SYNTAX

<pre><code>Get-HPOVApplianceDateTime  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Updates any or all configuration parameters for the primary network interface on the appliance. All parameters are  Current settings will be retained for any parameters NOT specified.

#### PARAMETERS


`-ApplianceConnection [<Array>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectSessions} 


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
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Date/Time object.
 <p>
#### RELATED LINKS

* [Get-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVApplianceNetworkConfig) 
* [Set-HPOVApplianceNetworkConfig] (https://github.com/HewlettPackard/POSH-HPOneView/Set-HPOVApplianceNetworkConfig)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVApplianceDateTime
Time                          Time Zone                     NTP Servers                   NTP Polling
----                          ---------                     -----------                   -----------
2015-10-03T23:05:39.844Z      UTC                           {}


</pre>
This example passes in updated values to set for the appliance networking configuration.

            
            

***
<div align=right><a href="#Top">Top</a></div>


