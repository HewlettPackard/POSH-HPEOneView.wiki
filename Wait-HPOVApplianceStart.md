<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Wait-HPOVApplianceStart

#### SYNOPSIS

Wait for Appliance services to start.

#### SYNTAX

<pre><code> Wait-HPOVApplianceStart [-Hostname] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Internal module helper function to wait for the appliance services to start.  This helper function will be called by Send-HPOVRequest when the [System.Net.WebRequest] GetResponse() client generates an [Net.WebException] exception.  Then, this function will be called to provide the caller with an indication that the appliance is starting its services.  This will display two prompts:

1. An initial text-based progress bar while the System.Net.WebRequest is able to access the web service on the appliance to begin polling for service startup status.
2. Write-Progress indicator displaying the overall service startup.

If any service fails to startup, this function will cause a terminating error, informing the caller to go visit the appliance kiosk console to get more information about the startup error.

When the appliance successfully starts, this function will return.

#### PARAMETERS


`-Hostname <String>`

	Aliases [-Appliance] 

  
 Specify the appliance FQDN or IP Address without a valid connection created by using Connect-HPOVMgmt. 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**Write-Progress**_
 <p> The Write-Progress Cmdlet is used to display the startup progress.
 <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt) 
* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVApplianceStart -Appliance appliance.contoso.com

</pre>
Wait for the appliance to start, and specify the appliance name.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Wait-HPOVApplianceStart

#### SYNOPSIS

Wait for Appliance services to start.

#### SYNTAX

<pre><code> Wait-HPOVApplianceStart [[-Appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Internal module helper function to wait for the appliance services to start.  This helper function will be called by Send-HPOVRequest
when the [System.Net.WebRequest] GetResponse() client generates an [Net.WebException] exception.  Then, this function will be called
to provide the caller with an indication that the appliance is starting its services.  This will display two prompts:

1. An initial text-based progress bar while the System.Net.WebRequest is able to access the web service on the appliance to begin polling
   for service startup status.
2. Write-Progress indicator displaying the overall service startup.

If any service fails to startup, this function will cause a terminating error, informing the caller to go visit the appliance kiosk
console to get more information about the startup error.

When the appliance successfully starts, this function will return.

#### PARAMETERS


`-Appliance [<String>]`

	Specify the appliance FQDN or IP Address without a valid connection by using Connect-HPOVMgmt exists. 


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
<td>$script:HPOneViewAppliance </td></tr>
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
_**Write-Progress**_
 <p> The Write-Progress cmdlet is used to display the startup progress.
 <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt) 
* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVApplianceStart -Appliance appliance.contoso.com

</pre>
Wait for the appliance to start, and specify the appliance name.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Wait-HPOVApplianceStart

#### SYNOPSIS

Wait for Appliance services to start.

#### SYNTAX

<pre><code> Wait-HPOVApplianceStart [[-Appliance] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Internal module helper function to wait for the appliance services to start.  This helper function will be called by Send-HPOVRequest when the [System.Net.WebRequest] GetResponse() client generates an [Net.WebException] exception.  Then, this function will be called to provide the caller with an indication that the appliance is starting its services.  This will display two prompts:

1. An initial text-based progress bar while the System.Net.WebRequest is able to access the web service on the appliance to begin polling for service startup status.
2. Write-Progress indicator displaying the overall service startup.

If any service fails to startup, this function will cause a terminating error, informing the caller to go visit the appliance kiosk console to get more information about the startup error.

When the appliance successfully starts, this function will return.

#### PARAMETERS


`-Appliance [<String>]`

	Specify the appliance FQDN or IP Address without a valid connection by using Connect-HPOVMgmt exists. 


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
<td>$script:HPOneViewAppliance </td></tr>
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
_**Write-Progress**_
 <p> The Write-Progress cmdlet is used to display the startup progress.
 <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt) 
* [Send-HPOVRequest] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Send-HPOVRequest)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Wait-HPOVApplianceStart -Appliance appliance.contoso.com

</pre>
Wait for the appliance to start, and specify the appliance name.

            
            

***
<div align=right><a href="#Top">Top</a></div>


