<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Set-HPOVLoginMessage

#### SYNOPSIS

Set appliancce Login Message.

#### SYNTAX

<pre><code> Set-HPOVLoginMessage [-Message] &lt;String&gt; [[-Acknowledgement] &lt;Boolean&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Configure the Login Message for the connected appliance(s).  You can also set the Acknowledgement to be required.

#### PARAMETERS


`-Message <String>`

	The login message to set. 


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


`-Acknowledgement [<Boolean>]`

	Set to True if the login message should be acknowledged before authentication completes.  If set to True, the COnnect-HPOVMgmt Cmdlet will prompt the user to acknowledge the message, if -LoginAcknowledge is not provided in the Cmdlet parameters. 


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
<td>False </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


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
_**HPOneView.Appliance.LoginMessage**_
 <p> 
 If successful, returns a resource.
 <p>
#### RELATED LINKS

* [Get-HPOVLoginMessage] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLoginMessage)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Set-HPOVLoginMessage -Message '************************************
>> *****        WARNING        ********
>> ************************************
>> Updated Message: This management appliance is a company owned asset and provided for the exclusive use of authorized personnel. Unauthorized use or
>> abuse of this system may lead to corrective action including termination, civil and/or criminal penalties.'
>> -Acknowledgement $true


</pre>
Set the Login Message from all connected appliances.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $Message = '************************************
>> *****        WARNING        ********
>> ************************************
>> Updated Message: This management appliance is a company owned asset and provided for the exclusive use of authorized personnel. Unauthorized use or
>> abuse of this system may lead to corrective action including termination, civil and/or criminal penalties.'
>>
PS C:\> Set-HPOVLoginMessage -Message $Message -Acknowledgement $true -ApplianceConnection hpov.domain.com


</pre>
Set the Login Message from the specified appliance connection.

            
            

***
<div align=right><a href="#Top">Top</a></div>


