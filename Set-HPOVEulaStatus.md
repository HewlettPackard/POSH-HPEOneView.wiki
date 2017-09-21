<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Set-HPOVEulaStatus
<p>
Accept the EULA and set support access for the specified appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVEulaStatus [-Appliance] &lt;Object&gt; [-SupportAccess] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Accept the EULA and set support access for the specified appliance.


### Parameters

-Appliance &lt;Object&gt;<p>
The FQDN or IP Address of an HPE OneView appliance or HPOneView.Applinace.Connection must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SupportAccess &lt;String&gt;<p>
Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Version and current support access state



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Set-HPOVEulaStatus -Appliance appliance.contoso.com -supportAccess "yes"
</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.



### Related Links

* [Get-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Set-HPOVEulaStatus
<p>
Accept the EULA and set support access for the specified appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVEulaStatus [-Appliance] &lt;Object&gt; [-SupportAccess] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Accept the EULA and set support access for the specified appliance.


### Parameters

-Appliance &lt;Object&gt;<p>
The FQDN or IP Address of an HPE OneView appliance or HPOneView.Applinace.Connection must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SupportAccess &lt;String&gt;<p>
Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Version and current support access state



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Set-HPOVEulaStatus -Appliance appliance.contoso.com -supportAccess "yes"
</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.



### Related Links

* [Get-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Set-HPOVEulaStatus
<p>
Accept the EULA and set support access for the specified appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVEulaStatus [-Appliance] &lt;String&gt; [-SupportAccess] &lt;String&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Accept the EULA and set support access for the specified appliance.


### Parameters

-Appliance &lt;String&gt;<p>
The FQDN or IP Address of an HPE OneView appliance must be provided.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>0</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -SupportAccess &lt;String&gt;<p>
Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'.

<table><tbody><tr><td>Aliases</td><td>None</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 


### Return Values

_**System.Management.Automation.PSCustomObject**_

 

Version and current support access state.




### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Set-HPOVEulaStatus -Appliance appliance.contoso.com -supportAccess "yes"
</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.



### Related Links

* [Get-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Set-HPOVEulaStatus
<p>
Accept the EULA and set support access for the specified appliance.

### SYNTAX
<p>
<pre><code>Set-HPOVEulaStatus [-supportAccess] &lt;supportAccess&gt;[ [-appliance] &lt;appliance&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Accept the EULA and set support access for the specified appliance.


### Parameters

-supportAccess &lt;supportAccess&gt;<p>
Set to 'yes' to allow HP suport access to the appliance, otherwise set to 'no'.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 -appliance &lt;appliance&gt;<p>
The hostname or IP address of the HP OneView appliance. If not specified, a connection must already be established with Connect-HPOVMgmt.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>false</td></tr><tr><td>Position?</td><td>2</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**System.Management.Automation.PSCustomObject**_
 
Version and current support access state.



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Connect-HPOVMgmt appliance.contoso.com administrator MyPassw0rd
PS C:\> Set-HPOVEulaStatus -supportAccess "yes"

</pre>
Connects to a specific appliance, accepting the EULA and enable Support Access.



### Related Links

* [Get-HPOVEulaStatus](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVEulaStatus)
* [Connect-HPOVMgmt](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Connect-HPOVMgmt)


***
<div align=right><a href="#Top">Top</a></div>
