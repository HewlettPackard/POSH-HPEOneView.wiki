<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Disconnect-HPOVMgmt

#### SYNOPSIS

Disconnect from the appliance.

#### SYNTAX

<pre><code> Disconnect-HPOVMgmt [[-Hostname] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet disconnects the specified or all HPE OneView appliance session(s).

#### PARAMETERS


`-Hostname [<Object>]`

	The destination appliance to process the request.  When specifying a Value, it must match the HostName attribute of a valid HPOneView.Appliance.Connection object within the Global $ConnectedSessions variable.  If no match is found, or no HPOneView.Appliance.Connection objects exist, an error will be thrown. 

  
 Default Value: All valid Appliance Connections within $Global:ConnectedSessions 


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
<td>[System.Collections.ArrayList]${Global:ConnectedSessions}.Clone() </td></tr>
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
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $Connection1 = Connect-HPOVMgmt MyAppliance.domain.com
PS C:\> Disconnect-HPOVMgmt $Connection1


</pre>
Disconnect from the specific appliance session.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Disconnect-HPOVMgmt

</pre>
Disconnect all appliance sessions.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Disconnect-HPOVMgmt

#### SYNOPSIS

Disconnect from the appliance.

#### SYNTAX

<pre><code> Disconnect-HPOVMgmt  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet disconnects the session to the HP OneView appliance.

#### PARAMETERS


`- <>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td></td></tr>
<tr>
<td>Position?</td>
<td></td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td></td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Disconnect-HPOVMgmt

</pre>
Disconnect from the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Disconnect-HPOVMgmt

#### SYNOPSIS

Disconnect from the appliance.

#### SYNTAX

<pre><code> Disconnect-HPOVMgmt  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet disconnects the session to the HP OneView appliance.

#### PARAMETERS


`- <>`

	 


<table>
<tbody>
<tr>
<td>Aliases</td>
<td>None</td></tr>
<tr>
<td>Required?</td>
<td></td></tr>
<tr>
<td>Position?</td>
<td></td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td></td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Connect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Disconnect-HPOVMgmt

</pre>
Disconnect from the appliance.

            
            

***
<div align=right><a href="#Top">Top</a></div>


