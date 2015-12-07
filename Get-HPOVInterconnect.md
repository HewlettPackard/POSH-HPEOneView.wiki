<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVInterconnect

#### SYNOPSIS

Retrieve Interconnect resource(s).

#### SYNTAX

<pre><code>Get-HPOVInterconnect  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Interconnects or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-Name [<String>]`

	The name of the interconnect to retrieve. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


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
<td>2</td></tr>
<tr>
<td>Default value</td>
<td>${Global:ConnectedSessions} </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-Export [<String>]`

	Aliases [-x, -exportFile] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVInterconnect. 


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
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_HPOneView.Networking.Interconnect [System.Management.Automation.PSCustomObject]_

Single Interconnect object.

 
_System.Array_

Multiple Interconnect objects.

 
_An Interconnect or collection of Interconnects_

#### RELATED LINKS

* [Get-HPOVInterconnectType] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVInterconnectType) 
* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVInterconnect

</pre>
Returns all Interconnects managed by all connected appliances to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, Interconnect 1"

</pre>
Returns just the Encl1, Interconnect 1 Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myICs = Get-HPOVInterconnect

</pre>
Returns the Get-HPOVInterconnect query and stores it in the object $myICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect -exportFile "c:\myApplianceConfig\ICs.json"

</pre>
Returns the Get-HPOVInterconnect query results to the file c:\myApplianceConfig\ICs.json

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVInterconnect

#### SYNOPSIS

Retrieve Interconnect resource(s).

#### SYNTAX

<pre><code>Get-HPOVInterconnect  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Interconnects or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the interconnect to retrieve. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVInterconnect. 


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


`-Report [<SwitchParameter>]`

	Aliases [-list] 

 Generate a report of the Interconnect or Interconnects. 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_HPOneView.Networking.Interconnect [System.Management.Automation.PSCustomObject]_

Single Interconnect object.

 
_System.Array_

Multiple Interconnect objects.

 
_An Interconnect or collection of Interconnects_

#### RELATED LINKS

* [Get-HPOVInterconnectType] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVInterconnectType) 
* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup) 
* [Show-HPOVPortStatistics] (https://github.com/HewlettPackard/POSH-HPOneView/Show-HPOVPortStatistics)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVInterconnect

</pre>
Returns all Interconnects managed by the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, Interconnect 1"

</pre>
Returns just the Encl1, Interconnect 1 Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myICs = Get-HPOVInterconnect

</pre>
Returns the Get-HPOVInterconnect query and stores it in the object $myICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect -exportFile "c:\myApplianceConfig\ICs.json"

</pre>
Returns the Get-HPOVInterconnect query results to the file c:\myApplianceConfig\ICs.json
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVInterconnect -report

</pre>
Generate a report of all Logical Interconnects

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVInterconnect

#### SYNOPSIS

Retrieve Interconnect resource(s).

#### SYNTAX

<pre><code>Get-HPOVInterconnect  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Retrieves a list of all Interconnects or just specific ones via a query if the name parameter is provided.  The output can be sent to a file using the exportFile parameter.

#### PARAMETERS


`-name [<String>]`

	The name of the interconnect to retrieve. 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-exportFile [<String>]`

	Aliases [-x, -export] 

 The full path and file name to export the contents retrieved from the call to Get-HPOVInterconnect. 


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


`-Report [<SwitchParameter>]`

	Aliases [-list] 

 Generate a report of the Interconnect or Interconnects. 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Interconnect

 
_System.Array_

Multiple Interconnects

 
_An Interconnect or collection of Interconnects_

#### RELATED LINKS

* [Get-HPOVInterconnectType] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVInterconnectType) 
* [New-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/New-HPOVLogicalInterconnectGroup) 
* [Get-HPOVLogicalInterconnectGroup] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVLogicalInterconnectGroup)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVInterconnect

</pre>
Returns all Interconnects managed by the appliance to standard output.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVInterconnect "Encl1, Interconnect 1"

</pre>
Returns just the Encl1, Interconnect 1 Interconnect object to standard output.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myICs = Get-HPOVInterconnect

</pre>
Returns the Get-HPOVInterconnect query and stores it in the object $myICs
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVInterconnect -exportFile "c:\myApplianceConfig\ICs.json"

</pre>
Returns the Get-HPOVInterconnect query results to the file c:\myApplianceConfig\ICs.json
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVInterconnect -report

</pre>
Generate a report of all Logical Interconnects

            
            

***
<div align=right><a href="#Top">Top</a></div>


