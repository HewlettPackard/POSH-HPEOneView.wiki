
<a name="top"></a>

#### <a href="#110">Library Version 1.10</a>
#### <a href="#120">Library Version 1.20</a>

<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVNetworkSetCTInfo

#### SYNOPSIS

Helper function to retrieve the Connection Template for a specific Network Set or collection of Network Sets.

#### SYNTAX

<pre><code>Get-HPOVNetworkSetCTInfo [-netsets] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add the default connection information to the network set resource.

Note that the connection information is already included in objects returned from New-HPOVNetworkSet or Get-HPOVNetworkSet; this call is normally only needed when the network resource has been returned from a call to Send-HPOVRequest.

#### PARAMETERS

`-netsets <Object>`

A collection of network set resources. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

Single Network Set

 
_System.Array_

Multiple Network Sets

 
_The network set resources with included default connection information._

#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSet)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $netset = Send-HPOVRequest /rest/network-sets/fbfd5640-552e-4f2c-818d-7c7c60837665
PS C:\> Get-HPOVNetworkSetCTInfo $netset


</pre>
Get the network set resource & connection information for /rest/network-sets/fbfd5640-552e-4f2c-818d-7c7c60837665

            
            
***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVNetworkSetCTInfo

#### SYNOPSIS

Helper function to retrieve the Connection Template for a specific Network Set or collection of Network Sets.

#### SYNTAX

<pre><code>Get-HPOVNetworkSetCTInfo [-netsets] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add the default connection information to the network set resource. 
Note that the connection information is already included in objects returned from New-HPOVNetworkSet or Get-HPOVNetworkSet; this call is normally only needed when the network resource has been returned from a call to Send-HPOVRequest.

#### PARAMETERS

`-netsets <Object>`

A collection of network set resources. 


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

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

   Single Network Set

 
_System.Array_

Multiple Network Sets

 
_The network set resources with included default connection information._

#### RELATED LINKS

* [Get-HPOVNetworkSet] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVNetworkSet)

#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $netset = Send-HPOVRequest /rest/network-sets/fbfd5640-552e-4f2c-818d-7c7c60837665
PS C:\> Get-HPOVNetworkSetCTInfo $netset

</pre>
Get the network set resource & connection information for /rest/network-sets/fbfd5640-552e-4f2c-818d-7c7c60837665

            
            
***
<div align=right><a href="#Top">Top</a></div>


