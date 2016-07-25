<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
<a name="2.00"></a>
### <u>HPE OneView 2.00 Library</u>
<p>
## Connect-HPOVMgmt
<p>
Initiate a connection to an HPE OneView appliance.
### SYNTAX
<p>
<pre><code>Connect-HPOVMgmt [-Hostname] &lt;String&gt; [-UserName] &lt;String&gt; [-Password] &lt;String&gt; [-AuthLoginDomain] &lt;String&gt;[ [-LoginAcknowledge] &lt;SwitchParameter&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Establish a connection with the specified HPE OneView appliance.  Logs the user into the appliance and establishes a session for use with subsequent requests.  Prompts will be displayed for any omitted values.
        
Appliance hostname or IP can include an alternate TCP port number.  While the appliance does not allow the default TCP port 443 to be changed, the appliance could reside behind a firewall, which is redirecting an alternate TCP port number.

### Parameters

-AuthLoginDomain &lt;String&gt;<p>
Aliases [-AuthProvider]

The Directory Name for LDAP/Active Directory authentication, or LOCAL for appliance internal user accounts.  
	
Default is determined by examinig registry at HKCU\Software\Hewlett-Packard\HPOneView, and if a valid REG_SZ property of 'AuthProvider#{Hostname' exists  This REG property is configured when Set-HPOVLDAPDefaultDirectory is used. Otherwise, 'LOCAL'.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td>LOCAL</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Hostname &lt;String&gt;<p>
Aliases [-appliance]

The hostname or IP address of the appliance.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -LoginAcknowledge &lt;SwitchParameter&gt;<p>
When a Login Message has been configured and acknowledgement is Required, use this parameter to acknowledge it during the initial call.  Otherwise, if omitted, and a Login Banner acknowledgement is required, the caller will be prompted.  This prompt does not support the -Confirm parameter.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>False</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Password &lt;String&gt;<p>
Aliases [-p]

Password to log into the appliance.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -UserName &lt;String&gt;<p>
Aliases [-u, -user]

User name to authenticate.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_
<p> <p>### Return Values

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
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com
ConnectionID Name                   UserName      AuthLoginDomain
------------ ----                   --------      ---------------
1            myappliance.domain.com Administrator LOCAL

</pre><p>
Connect to a specific appliance FQDN.  The user will be prompted for authentication provider, user name and password.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com:11223
</pre><p>
Connect to a specific appliance, where the target TCP port isn't the default.  The user will be prompted for authentication provider, user name and password.

### Related Links

* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)
* [Start-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVLibraryTrace)
* [Stop-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)

<div align=right><a href="#Top">Top</a></div>

<a name="1.20"></a>
### <u>HPE OneView 1.20 Library</u>
<p>
## Connect-HPOVMgmt
<p>
Initiate a connection to an HP OneView appliance.
### SYNTAX
<p>
<pre><code>Connect-HPOVMgmt [-appliance] &lt;appliance&gt;[ [-authProvider] &lt;authProvider&gt;] [-User] &lt;User&gt;[ [-password] &lt;password&gt;] [&lt;CommonParameters&gt;]</code></pre>
### Detailed Description
<p>
Establish a connection with the specified HP OneView appliance.  Logs the user into the appliance and establishes a session for use with subsequent requests.  Prompts will be displayed for any omitted values.
        
Appliance hostname or IP can include an alternate TCP port number.  While the appliance does not allow the default TCP port 443 to be changed, the appliance could reside behind a firewall, which is redirecting an alternate TCP port number.

### Parameters

-appliance &lt;appliance&gt;<p>
The hostname or IP address of the appliance.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -authProvider &lt;authProvider&gt;<p>
The Directory Name for LDAP/Active Directory authentication, or LOCAL for appliance internal user accounts.  The Directory Name does not need to match the Active Directory or LDAP Authentication Realm name.  It is the Authentication Directory Display Name configured on the HP OneView Appliance.

Default is LOCAL.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>4</td></tr><tr><td>Default value</td><td>LOCAL</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -User &lt;User&gt;<p>
Aliases [-u]
User name to authenticate.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -password &lt;password&gt;<p>
Aliases [-p]
Password to log into the appliance.

<table><tbody><tr><td>Aliases</td><td></td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>3</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
<p> <p>### Return Values

_**None.**_
<p> On successful auth, command prompt will display [username]@[appliance].  If console prompt is disabled via the Set-HPOVPrompt cmdlet, Show-HPOVAppliance can be used.
<p> _**System.Management.Automation.PSCustomObject**_
<p> On error, appliance response is returned.
<p>### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com
</pre><p>
Connect to a specific appliance FQDN.  The user will be prompted for authentication provider, user name and password.

 <pre> -------------------------- EXAMPLE 2 --------------------------<p>
PS C:\> Connect-HPOVMgmt -appliance myappliance.domain.com:11223
</pre><p>
Connect to a specific appliance, where the target TCP port isn't the default.  The user will be prompted for authentication provider, user name and password.

 <pre> -------------------------- EXAMPLE 3 --------------------------<p>
PS C:\> Connect-HPOVMgmt -Appliance myappliance.domain.com -Username MyAccount@domain.com -Password MyPassword -AuthProvider MyDomain
Connect to a specific appliance, using an Authentication Directory User Account.

</pre><p>
Note: MyDomain is the Display Name of the Authentication Directory configured on the appliance, and does not necessarily match the Active Directory or LDAP Authentication Realm name.

### Related Links

* [Disconnect-HPOVMgmt] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disconnect-HPOVMgmt)

<div align=right><a href="#Top">Top</a></div>

