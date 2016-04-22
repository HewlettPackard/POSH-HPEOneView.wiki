<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Send-HPOVRequest

#### SYNOPSIS

Sends a request to the management appliance

#### SYNTAX

<pre><code> Send-HPOVRequest [-uri] &lt;String&gt; [[-method] &lt;String&gt;] [[-body] &lt;Object&gt;] [[-start] &lt;Int32&gt;] [[-count] &lt;Int32&gt;] [[-addHeader] &lt;Hashtable&gt;] [[-Hostname] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Receives the request input, properly constructs and formats the request header and body and sends the request to the management appliance.  This is the main Cmdlet that interacts with the appliance.

The message body can contain valid JSON data, with the correct URI and accepted HTTP method accepted by the target resource manager.  Please see the on-appliance Resource Model for more information (https://[appliance_IP]/help/cic/en/content/images/api/.)

#### PARAMETERS


`-uri <String>`

	The uri that identifies the required resource on the appliance. 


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


`-method [<String>]`

	The request HTTP Method. 

  
 * "GET" (default) to get a resource from the appliance (read) 
 * "POST" to create a new resource 
 * "PUT" to modify a resource (write) 
 * "PATCH" to modify a resource (write), with specific attributes set to values, other attributes should be set to $null. 
 * "DELETE" to delete a resource 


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
<td>GET </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-body [<Object>]`

	Body for the request.  Required if the method is POST or PUT. 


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


`-start [<Int32>]`

	For GETs on resource collections, this specifies the starting index in the collection. 

 If not specified, collection members starting from the beginning are returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-count [<Int32>]`

	For GETs on resource collections, this specifies the number of collection members to return. 

 If not specified, all members of the collection are returned from this function. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-addHeader [<Hashtable>]`

	If additional headers are needed/required than the defaults, include header names and values within a Hashtable. 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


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
<td>named</td></tr>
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
_**None. You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Single object returned from appliance. If Async task, a Hashtable is returned with the following contents:
 
     @{
         uri = TaskUri;
         category = "tasks";
         type = "TaskResourceV2";
         taskState = "New";
         resource = @{};
     }
 <p> _**System.Array**_
 <p> If collection of resources (.i.e. GET /rest/ethernet-networks)
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no resources are found, a PsCustomObject is returned that contains:
 
 	@{
 		statusCode = [int]HTTP Status Code;
 		statusMessage = [string]HTTP Status Message;
 		lastCall = [string]URI;
 	}
 <p>
#### RELATED LINKS

* [Connect-HPOVmgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVmgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Send-HPOVRequest "/rest/enclosures"

</pre>
Returns all the enclosure objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $e = Send-HPOVRequest "/rest/enclosures/SGH2X6J1" -Appliance MyAppliance.domain.com
PS C:\> $e.name = "New Name"
PS C:\> Send-HPOVRequest $e.uri "PUT" $e -Appliance MyAppliance.domain.com


</pre>
Updates the name of the enclosure object specified by the uri and Appliance Connection name.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Send-HPOVRequest

#### SYNOPSIS

Sends a request to the management appliance

#### SYNTAX

<pre><code> Send-HPOVRequest [-uri] &lt;String&gt; [[-method] &lt;String&gt;] [[-body] &lt;Object&gt;] [[-start] &lt;Int32&gt;] [[-count] &lt;Int32&gt;] [[-addHeader] &lt;Hashtable&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Receives the request input, properly constructs and formats the request header and body and sends the request to the management appliance.  This is the main cmdlet that interacts with the appliance.

The message body can contain valid JSON data, with the correct URI and accepted HTTP method accepted by the target resource manager.  Please see the on-appliance Resource Model for more information (https://[appliance_IP]/help/cic/en/content/images/api/.)

#### PARAMETERS


`-uri <String>`

	The uri that identifies the required resource on the appliance. 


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


`-method [<String>]`

	Optional. The request HTTP Method. 

  
 * "GET" (default) to get a resource from the appliance (read) 
 * "POST" to create a new resource 
 * "PUT" to modify a resource (write) 
 * "DELETE" to delete a resource 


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
<td>GET </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-body [<Object>]`

	Optional. Body for the request.  Required if the method is POST or PUT. 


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


`-start [<Int32>]`

	Optional. For GETs on resource collections, this specifies the starting index in the collection. 

 If not specified, collection members starting from the beginning are returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-count [<Int32>]`

	Optional. For GETs on resource collections, this specifies the number of collection members to return. 

 If not specified, all members of the collection are returned from this function. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-addHeader [<Hashtable>]`

	Optional. If additional headers are needed/required than the defaults, include header names and values within a Hashtable. 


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
<td>6</td></tr>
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
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> If collection of resources (.i.e. GET /rest/ethernet-networks)
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Single object returned from appliance
 
     If Async task, a Hashtable is returned with the following contents:
 
         @{
             uri = TaskUri;
             category = "tasks";
             type = "TaskResourceV2";
             taskState = "New";
             resource = @{};
         }
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no resources are found, a PsCustomObject is returned that contains:
 
         @{
             statusCode = [int]HTTP Status Code;
             statusMessage = [string]HTTP Status Message;
             lastCall = [string]URI;
         }
 <p>
#### RELATED LINKS

* [Connect-HPOVmgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVmgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Send-HPOVRequest "/rest/enclosures"

</pre>
Returns all the enclosure objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $e = Send-HPOVRequest "/rest/enclosures/SGH2X6J1"
PS C:\> $e.name = "New Name"
PS C:\> Send-HPOVRequest $e.uri "PUT" $e


</pre>
Updates the name of the enclosure object specified by the uri.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Send-HPOVRequest

#### SYNOPSIS

Sends a request to the management appliance

#### SYNTAX

<pre><code> Send-HPOVRequest [-uri] &lt;String&gt; [[-method] &lt;String&gt;] [[-body] &lt;Object&gt;] [[-start] &lt;Int32&gt;] [[-count] &lt;Int32&gt;] [[-addHeader] &lt;Hashtable&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Receives the request input, properly constructs and formats the request header and body and sends the request to the management appliance.  This is the main cmdlet that interacts with the appliance.

The message body can contain valid JSON data, with the correct URI and accepted HTTP method accepted by the target resource manager.  Please see the on-appliance Resource Model for more information (https://[appliance_IP]/help/cic/en/content/images/api/.)

#### PARAMETERS


`-uri <String>`

	The uri that identifies the required resource on the appliance. 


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


`-method [<String>]`

	Optional. The request HTTP Method. 

  
 * "GET" (default) to get a resource from the appliance (read) 
 * "POST" to create a new resource 
 * "PUT" to modify a resource (write) 
 * "DELETE" to delete a resource 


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
<td>GET </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-body [<Object>]`

	Optional. Body for the request.  Required if the method is POST or PUT. 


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


`-start [<Int32>]`

	Optional. For GETs on resource collections, this specifies the starting index in the collection. 

 If not specified, collection members starting from the beginning are returned. 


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
<td>4</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-count [<Int32>]`

	Optional. For GETs on resource collections, this specifies the number of collection members to return. 

 If not specified, all members of the collection are returned from this function. 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>0 </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-addHeader [<Hashtable>]`

	Optional. If additional headers are needed/required than the defaults, include header names and values within a Hashtable. 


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
<td>6</td></tr>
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
_**None. You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Array**_
 <p> If collection of resources (.i.e. GET /rest/ethernet-networks)
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> Single object returned from appliance
 
     If Async task, a Hashtable is returned with the following contents:
 
         @{
             uri = TaskUri;
             category = "tasks";
             type = "TaskResourceV2";
             taskState = "New";
             resource = @{};
         }
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> If no resources are found, a PsCustomObject is returned that contains:
 
         @{
             statusCode = [int]HTTP Status Code;
             statusMessage = [string]HTTP Status Message;
             lastCall = [string]URI;
         }
 <p>
#### RELATED LINKS

* [Connect-HPOVmgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVmgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Send-HPOVRequest "/rest/enclosures"

</pre>
Returns all the enclosure objects managed by the appliance.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $e = Send-HPOVRequest "/rest/enclosures/SGH2X6J1"
PS C:\> $e.name = "New Name"
PS C:\> Send-HPOVRequest $e.uri "PUT" $e


</pre>
Updates the name of the enclosure object specified by the uri.

            
            

***
<div align=right><a href="#Top">Top</a></div>


