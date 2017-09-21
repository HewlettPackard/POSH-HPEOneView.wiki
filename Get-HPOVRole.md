<a name="top"></a>
 <h4><a href="#3.10">Library Version 3.10</a></h4>
 <h4><a href="#3.00">Library Version 3.00</a></h4>
 <h4><a href="#2.00">Library Version 2.00</a></h4>
 <h4><a href="#1.20">Library Version 1.20</a></h4>
 <a name="3.10"></a>

### <u>HPE OneView 3.10 Library</u>

## Get-HPOVRole
<p>
Get role of user.

### SYNTAX
<p>
<pre><code>Get-HPOVRole [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Deprecated cmdlet as of v2.0.  Please use the Get-HPOVUser CMDLET to retrieve User Roles.


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 



### Return Values

_**None.**_

 





### Examples


### Related Links

* [Set-HPOVUserRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole)
* [Get-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser)
* [New-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser)
* [Set-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="3.00"></a>

### <u>HPE OneView 3.00 Library</u>

## Get-HPOVRole
<p>
Get role of user.

### SYNTAX
<p>
<pre><code>Get-HPOVRole [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Deprecated cmdlet as of v2.0.  Please use the Get-HPOVUser CMDLET to retrieve User Roles.


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 



### Return Values

_**None.**_

 





### Examples


### Related Links

* [Set-HPOVUserRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole)
* [Get-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser)
* [New-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser)
* [Set-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="2.00"></a>

### <u>HPE OneView 2.00 Library</u>

## Get-HPOVRole
<p>
Get role of user.

### SYNTAX
<p>
<pre><code>Get-HPOVRole [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Deprecated Cmdlet as of v2.0.  Please use the Get-HPOVUser Cmdlet to retrieve User Roles.


### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.**_

 


### Return Values

_**None.**_

 



### Examples


### Related Links

* [Set-HPOVUserRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole)
* [Get-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser)
* [New-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser)
* [Set-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="1.20"></a>

### <u>HPE OneView 1.20 Library</u>

## Get-HPOVRole
<p>
Get role of user.

### SYNTAX
<p>
<pre><code>Get-HPOVRole [-Name] &lt;Name&gt; [&lt;CommonParameters&gt;]</code></pre>

### Detailed Description
<p>
Display the role the specified user account is assigned to.


### Parameters

-Name &lt;Name&gt;<p>
The name of the user account to have a role assigned.

<table><tbody><tr><td>Aliases</td><td>None.</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>1</td></tr><tr><td>Default value</td><td></td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>false</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this cmdlet.**_
 


### Return Values

_**HPOneView.Appliance.UserRole [System.Management.Automation.PSCustomObject]**_
 
Single Role

 _**System.Array**_
 
      Multiple Roles



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
PS C:\> Get-HPOVRole Sally
</pre>
Get the assigned role(s) for Sally's user account.



### Related Links

* [Set-HPOVUserRole](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUserRole)
* [Get-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVUser)
* [New-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/New-HPOVUser)
* [Set-HPOVUser](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Set-HPOVUser)


***
<div align=right><a href="#Top">Top</a></div>
