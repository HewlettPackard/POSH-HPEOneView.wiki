<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVApplianceDefaultConnection

#### SYNOPSIS

Set the Default Appliance Connection.

#### SYNTAX

<pre><code> Set-HPOVApplianceDefaultConnection [-Connection] &lt;Object&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

When establishing multiple Appliance Connections, this Cmdlet will help set one of the appliance connections stored in the ${Global:ConnectedSessions} variable to the default connection.  All Cmdlets that require a specific Appliance Connection will use the default.

#### PARAMETERS


`-Connection <Object>`

	Either the HPOneView.Appliance.Connection object, full or partial value of the connection objects Name property. 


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
_**HPOneView.Appliance.Connection**_
 <p> The Appliance Connection object either provided from the Connect-HPOVMgmt output or ${Global:ConnectedSessions} variable.
 <p>

#### OUTPUTS
_**System.Collections.ArrayList <HPOneView.Appliance.Connection>**_
 <p> Updated collection of [HPOneView.Appliance.Connection] Objects.
 <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt) 
* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $ConnectedSessions
ConnectionID Name                    UserName      AuthLoginDomain Default Connection
------------ ----                    --------      --------------- ------------------
1            Appliance1.domain.local administrator LOCAL           True
2            Appliance2.domain.local administrator LOCAL           False

PS C:\> Set-HPOVApplianceDefaultConnection 'Appliance2'

ConnectionID Name                    UserName      AuthLoginDomain Default Connection
------------ ----                    --------      --------------- ------------------
1            Appliance1.domain.local administrator LOCAL           False
2            Appliance2.domain.local administrator LOCAL           True


</pre>
Display the current appliance connections, then set the new default to 'Appliance2' using the parital name value.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $ConnectedSessions
ConnectionID Name                    UserName      AuthLoginDomain Default Connection
------------ ----                    --------      --------------- ------------------
1            Appliance1.domain.local administrator LOCAL           True
2            Appliance2.domain.local administrator LOCAL           False

PS C:\> $ConnectedSessions[1] | Set-HPOVApplianceDefaultConnection

ConnectionID Name                    UserName      AuthLoginDomain Default Connection
------------ ----                    --------      --------------- ------------------
1            Appliance1.domain.local administrator LOCAL           False
2            Appliance2.domain.local administrator LOCAL           True


</pre>
Display the current appliance connections, then set the new default to 'Appliance2' using the pipline by passing the HPOneView.Appliance.Connection object.

            
            

***
<div align=right><a href="#Top">Top</a></div>


