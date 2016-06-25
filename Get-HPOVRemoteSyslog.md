<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVRemoteSyslog

#### SYNOPSIS

Get the configured remote syslog settings.

#### SYNTAX

<pre><code> Get-HPOVRemoteSyslog [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

The remoteSyslog API provides the ability to configure remote logging on devices managed by OneView.  This Cmdlet handles retrieving the remote syslog configuration.

#### PARAMETERS


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
 Default Value: ${Global:ConnectedSessions} | ? Default 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.RemoteSyslog [System.Management.Automation.PSCustomObject]**_
 <p> 
 If successful, returns Appliance Syslog settings.
 <p> _**System.Collections.ArrayList <HPOneView.RemoteSyslog>**_
 <p> 
 Collection of Appliance Syslog settings.
 <p>
#### RELATED LINKS

* [Set-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVRemoteSyslog) 
* [Enable-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Enable-HPOVRemoteSyslog) 
* [Disable-HPOVRemoteSyslog] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVRemoteSyslog)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVRemoteSyslog
Appliance             Destination Port Enabled
---------             ----------- ---- -------
appliance1.domain.com                  False
appliance2.domain.com 10.150.20.1 514  True


</pre>
Get the current configuration from all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVRemoteSyslog -ApplianceConnection appliance1.domain.com
Appliance             Destination Port Enabled
---------             ----------- ---- -------
appliance1.domain.com                  False


</pre>
Get the current configuration from specified connected appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>


