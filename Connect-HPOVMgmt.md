<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Connect-HPOVMgmt

#### SYNOPSIS

Initiate a connection to an HPE OneView appliance.

#### SYNTAX

<pre><code> Connect-HPOVMgmt [-Hostname] &lt;String&gt; [[-AuthLoginDomain] &lt;String&gt;] [-UserName] &lt;String&gt; [[-password] &lt;String&gt;] [[-LoginAcknowledge] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Establish a connection with the specified HPE OneView appliance.  Logs the user into the appliance and establishes a session for use with subsequent requests.  Prompts will be displayed for any omitted values.
        
Appliance hostname or IP can include an alternate TCP port number.  While the appliance does not allow the default TCP port 443 to be changed, the appliance could reside behind a firewall, which is redirecting an alternate TCP port number.

#### PARAMETERS


`-Hostname <String>`

	Aliases [-appliance] 

  
 The hostname or IP address of the appliance. 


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


`-AuthLoginDomain [<String>]`

	Aliases [-AuthProvider] 

  
 The Directory Name for LDAP/Active Directory authentication, or LOCAL for appliance internal user accounts.   
 	 
 Default is determined by examinig registry at HKCU\Software\Hewlett-Packard\HPOneView, and if a valid REG_SZ property of 'AuthProvider#{Hostname' exists  This REG property is configured when Set-HPOVLDAPDefaultDirectory is used. Otherwise, 'LOCAL'. 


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
<td>LOCAL </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-UserName <String>`

	Aliases [-u, -user] 

  
 User name to authenticate. 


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


`-password [<String>]`

	Aliases [-p] 

  
 Password to log into the appliance. 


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


`-LoginAcknowledge [<SwitchParameter>]`

	When a Login Message has been configured and acknowledgement is Required, use this parameter to acknowledge it during the initial call.  Otherwise, if omitted, and a Login Banner acknowledgement is required, the caller will be prompted.  This prompt does not support the -Confirm parameter. 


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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**HPOneView.Appliance.Connection**_
 <p> When a valid connection is established with an appliance, this object is then added to ${Global:ConnectedSessions} connection tracker variable.
 
 The object returned will contain the following public properties:
 
 	==================================================================
 	| Name            | Type        | Value                          |
 	|-----------------------------------------------------------------
 	| AuthLoginDomain | String      | Local                          |
 	------------------------------------------------------------------
 	| ConnectionId    | Int			| 1								 |
 	------------------------------------------------------------------
 	| Name            | String		| Hostname value				 |
 	------------------------------------------------------------------
 	| SessionID		  | String		| auth string returned from API	 |
 	------------------------------------------------------------------
 	| SslChecked	  | Bool		| Internal Library flag			 |
 	------------------------------------------------------------------
 	| UserName		  | String		| Username value				 |
 	------------------------------------------------------------------
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> On error, appliance response is returned.
 <p>
#### RELATED LINKS

* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt) 
* [Start-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVLibraryTrace) 
* [Stop-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com
ConnectionID Name                   UserName      AuthLoginDomain
------------ ----                   --------      ---------------
1            myappliance.domain.com Administrator LOCAL


</pre>
Connect to a specific appliance FQDN.  The user will be prompted for authentication provider, user name and password.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com:11223

</pre>
Connect to a specific appliance, where the target TCP port isn't the default.  The user will be prompted for authentication provider, user name and password.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Connect-HPOVMgmt

#### SYNOPSIS

Initiate a connection to an HP OneView appliance.

#### SYNTAX

<pre><code> Connect-HPOVMgmt [-appliance] &lt;String&gt; [[-authProvider] &lt;String&gt;] [-User] &lt;String&gt; [[-password] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Establish a connection with the specified HP OneView appliance.  Logs the user into the appliance and establishes a session for use with subsequent requests.  Prompts will be displayed for any omitted values.
        
Appliance hostname or IP can include an alternate TCP port number.  While the appliance does not allow the default TCP port 443 to be changed, the appliance could reside behind a firewall, which is redirecting an alternate TCP port number.

#### PARAMETERS


`-appliance <String>`

	The hostname or IP address of the appliance. 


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


`-authProvider [<String>]`

	The Directory Name for LDAP/Active Directory authentication, or LOCAL for appliance internal user accounts.  The Directory Name does not need to match the Active Directory or LDAP Authentication Realm name.  It is the Authentication Directory Display Name configured on the HP OneView Appliance. 

  
 Default is LOCAL. 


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
<td>LOCAL </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-User <String>`

	Aliases [-u] 

 User name to authenticate. 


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


`-password [<String>]`

	Aliases [-p] 

 Password to log into the appliance. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**None.**_
 <p> On successful auth, command prompt will display [username]@[appliance].  If console prompt is disabled via the Set-HPOVPrompt cmdlet, Show-HPOVAppliance can be used.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> On error, appliance response is returned.
 <p>
#### RELATED LINKS

* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com

</pre>
Connect to a specific appliance FQDN.  The user will be prompted for authentication provider, user name and password.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com:11223

</pre>
Connect to a specific appliance, where the target TCP port isn't the default.  The user will be prompted for authentication provider, user name and password.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Connect-HPOVMgmt -Appliance myappliance.domain.com -Username MyAccount@domain.com -Password MyPassword -AuthProvider MyDomain
Connect to a specific appliance, using an Authentication Directory User Account.


</pre>
Note: MyDomain is the Display Name of the Authentication Directory configured on the appliance, and does not necessarily match the Active Directory or LDAP Authentication Realm name.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Connect-HPOVMgmt

#### SYNOPSIS

Initiate a connection to an HP OneView appliance.

#### SYNTAX

<pre><code> Connect-HPOVMgmt [-appliance] &lt;String&gt; [[-authProvider] &lt;String&gt;] [-User] &lt;String&gt; [-password] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Establish a connection with the specified HP OneView appliance.  Logs the user into the appliance and establishes a session for use with subsequent requests.  Prompts will be displayed for any omitted values.
        
Appliance hostname or IP can include an alternate TCP port number.  While the appliance does not allow the default TCP port 443 to be changed, the appliance could reside behind a firewall, which is redirecting an alternate TCP port number.

#### PARAMETERS


`-appliance <String>`

	The hostname or IP address of the appliance. 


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


`-authProvider [<String>]`

	The Directory Name for LDAP/Active Directory authentication, or LOCAL for appliance internal user accounts.  The Directory Name does not need to match the Active Directory or LDAP Authentication Realm name.  It is the Authentication Directory Display Name configured on the HP OneView Appliance. 

  
 Default is LOCAL. 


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
<td>LOCAL </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-User <String>`

	Aliases [-u] 

 User name to authenticate. 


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


`-password <String>`

	Aliases [-p] 

 Password to log into the appliance. 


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


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**None.**_
 <p> On successful auth, command prompt will display [username]@[appliance].  If console prompt is disabled via the Set-HPOVPrompt cmdlet, Show-HPOVAppliance can be used.
 <p> _**System.Management.Automation.PSCustomObject**_
 <p> On error, appliance response is returned.
 <p>
#### RELATED LINKS

* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.acme.com

</pre>
Connect to a specific appliance FQDN.  The user will be prompted for authentication provider, user name and password.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Connect-HPOVMgmt -appliance myappliance.acme.com:11223

</pre>
Connect to a specific appliance, where the target TCP port isn't the default.  The user will be prompted for authentication provider, user name and password.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Connect-HPOVMgmt -Appliance myappliance.domain.com -Username MyAccount@domain.com -Password MyPassword -AuthProvider MyDomain
Connect to a specific appliance, using an Authentication Directory User Account.


</pre>
Note: MyDomain is the Display Name of the Authentication Directory configured on the appliance, and does not necessarily match the Active Directory or LDAP Authentication Realm name.

            
            

***
<div align=right><a href="#Top">Top</a></div>


