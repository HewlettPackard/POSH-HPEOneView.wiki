<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Show-HPOVSanEndpoint

#### SYNOPSIS

View Managed SAN FC Endpoints.

#### SYNTAX

<pre><code> Show-HPOVSanEndpoint [[-SAN] &lt;Object&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> Show-HPOVSanEndpoint [-WWN] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will dispay the Managed SAN endpoints, or FC addresses, their node information, and Zone Name.  By default, all SAN endpoints will be returned.  You can filter the results based on Managed SAN resource or WWN address.

#### PARAMETERS


`-SAN [<Object>]`

	THe Managed SAN Resource Object or Name.  Cannot be combined with the WWN parameter. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-WWN <String>`

	The WWN of the node you are looking for.  Cannot be combined with the SAN parameter. 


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
<td>named</td></tr>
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

  
 Specify one or more HPOneView.Appliance.Connection object(s) or Name property value(s). 
  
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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneview.Storage.ManagedSan**_
 <p> Managed SAN resource from Get-HPOVManagedSan
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task.
 <p>
#### RELATED LINKS

* [Get-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVManagedSan) 
* [Set-HPOVManagedSan] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVManagedSan) 
* [Get-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVSanManager) 
* [Set-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVSanManager) 
* [Update-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Update-HPOVSanManager) 
* [Remove-HPOVSanManager] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVSanManager)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Show-HPOVSanEndpoint
Appliance WWN                     Port Type Online SAN Name Zone Name
--------- ---                     --------- ------ -------- ---------
hpov-tot2 10:00:F6:9F:5F:70:00:02 N_Port    False  SAN1_1   Node_1_8
hpov-tot2 20:00:00:02:AC:00:08:DF N_Port    True   SAN1_1   Node_1_8
hpov-tot2 20:00:00:02:AC:00:08:E3 N_Port    True   SAN1_1   Node_1_8
hpov-tot2 10:00:F6:9F:5F:70:00:00 N_Port    False  SAN1_0   Node_1_7
hpov-tot2 20:00:00:02:AC:00:08:E2 N_Port    True   SAN1_0   Node_1_7
hpov-tot2 20:00:00:02:AC:00:08:DE N_Port    True   SAN1_0   Node_1_7
hpov-tot2 AA:AA:AA:AA:AA:AA:AA:AA N_Port    False  SAN1_0   dummy_zone
hpov-tot2 20:00:00:02:AC:00:09:03 N_Port    True   SAN1_0
hpov-tot2 00:00:4A:2B:21:E0:00:1B N_Port    True   SAN1_1
hpov-tot2 20:00:00:02:AC:00:09:04 N_Port    True   SAN1_1
hpov-tot2 00:00:4A:2B:21:E0:00:14 N_Port    True   SAN1_0
hpov-tot2 00:00:4A:2B:21:E0:00:0D N_Port    True   SAN1_1
hpov-tot2 20:00:00:02:AC:00:09:00 N_Port    True   SAN1_1
hpov-tot2 20:00:00:02:AC:00:08:FF N_Port    True   SAN1_0
hpov-tot2 00:00:4A:2B:21:E0:00:06 N_Port    True   SAN1_0


</pre>
Return all SAN Endpoints from the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVManagedSan SAN1_1 | Show-HPOVSanEndpoint
Appliance WWN                     Port Type Online SAN Name Zone Name
--------- ---                     --------- ------ -------- ---------
hpov-tot2 20:00:00:02:AC:00:08:E3 N_Port    True   SAN1_1   Node_1_8
hpov-tot2 10:00:F6:9F:5F:70:00:02 N_Port    False  SAN1_1   Node_1_8
hpov-tot2 20:00:00:02:AC:00:08:DF N_Port    True   SAN1_1   Node_1_8
hpov-tot2 00:00:4A:2B:21:E0:00:1B N_Port    True   SAN1_1
hpov-tot2 20:00:00:02:AC:00:09:04 N_Port    True   SAN1_1
hpov-tot2 00:00:4A:2B:21:E0:00:0D N_Port    True   SAN1_1
hpov-tot2 20:00:00:02:AC:00:09:00 N_Port    True   SAN1_1


</pre>
Return all SAN Endpoints for the specified Managed SAN resource from the appliance.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Show-HPOVSanEndpoint -WWN 10:00:F6:9F:5F:70:00:02
Appliance WWN                     Port Type Online SAN Name Zone Name
--------- ---                     --------- ------ -------- ---------
hpov-tot2 10:00:F6:9F:5F:70:00:02 N_Port    False  SAN1_1   Node_1_8


</pre>
Return the specific SAN Endpoint from the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>


