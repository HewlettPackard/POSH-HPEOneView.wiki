:information_source: <strong>Note:</strong> This Wiki is no longer the source for HPE OneView PowerShell Library documentation.  The new location is <a href="https://hpe-docs.gitbook.io/posh-hponeview/">here</a>.

Please update your local offline help system using `Get-Help <ModuleName>` to dwonload the latest offline help contents.
 <h4><a href="#5.00">Library Version 5.00</a></h4>
 <h4><a href="#4.20">Library Version 4.20</a></h4>
 <h4><a href="#4.10">Library Version 4.10</a></h4>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 5.00
<p>
Get-HPOVAuditLogArchive

### Syntax
<p>
<pre><code>Get-HPOVAuditLogArchive [[-Location] &lt;System.IO.DirectoryInfo&gt;] [[-ApplianceConnection] &lt;Object&gt;] [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
The audit log contains a record of actions performed on the appliance, which you can use for individual accountability. Because the logs are rolled over periodically to prevent them from getting too large, Hewlett Packard Enterprise recommends downloading the audit logs to monitor the actions being performed. You can also download the audit logs periodically to maintain a long-term audit history.

Each user has a unique logging ID per session, enabling you to follow a user?s trail in the audit log. Some actions are performed by the appliance and might not have a logging ID.

A breakdown of an audit entry follows:

    * Date/time - The date and time of the event
    * Internal component ID - The unique identifier of an internal component
    * Reserved - The organization ID. Reserved for internal use
    * User domain - The login domain name of the user
    * User name/ID - The user name
    * Session ID - The user session ID associated with the message
    * Task ID - The URI of the task resource associated with the message
    * Client host/IP - The client (browser) IP address identifies the client machine that initiated the request
    * Result - The result of the action, which can be one of the following values:
        * SUCCESS
        * FAILURE
        * SOME_FAILURES
        * CANCELED
        * KILLED
    * Action - A description of the action, which can be one of the following values:
        * ADD
        * MODIFY
        * DELETE
        * ACCESS
        * RUN
        * LIST
        * ENABLE
        * DISABLE
        * SAVE
        * SETUP
        * UNSETUP
        * DEPLOY
        * START
        * DONE
        * KILLED
        * CANCELED
        * LOGIN
        * LOGOUT
        * DOWNLOAD_START
    * Severity - A description of the severity of the event, which can be one of the following values, listed in descending order of importance:
        * INFO
        * NOTICE
        * WARNING
        * ERROR
        * ALERT
        * CRITICAL
    * Resource category - For REST API category information, see the HPE OneView API Reference.
    * Resource URI/name - The resource URI/name associated with the task
    * Message - The output message that appears in the audit log

The audit log includes entries for all Maintenance console events except for viewing.

Use this Cmdlet to retrieve appliance audit log archive, which contains all available audit log entries, in ZIP format.

Minimum required privileges:  Infrastructure administrator

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
One or more Appliance Connection Objects, Connection ID, or Connection Name.  If omitted, all connected appliances will be processed.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Location &lt;System.IO.DirectoryInfo&gt;<p>
The full path to where the audit log will be saved to.  If omitted, current directory location will be used.

<table><tbody><tr><td>Aliases</td><td>save</td></tr><tr><td>Required?</td><td>False</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(get-location).Path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 



### Return Values

_**System.IO.FileInfo**_

 

The generated audit log File



### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVAuditLogArchive -Location C:\Temp</pre>
Save the Appliance audit log archive to C:\Temp



### Related Links

* [Get-HPOVAuditLog](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVAuditLog)
* [Online: ](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Online: )


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.20
<p>
Get-HPOVAuditLogArchive

### Syntax
<p>
<pre><code>Get-HPOVAuditLogArchive [-Location] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Use this Cmdlet to download the on appliance audit log.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
One or more Appliance Connection Objects, Connection ID, or Connection Name.  If omitted, all connected appliances will be processed.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Location &lt;String&gt;<p>
The full path to where the audit log will be saved to.  If omitted, current directory location will be used.

<table><tbody><tr><td>Aliases</td><td>save</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(get-location).Path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 



### Return Values

_**The generated audit log File**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVAuditLogArchive c:	emp
</pre>
Save the Appliance audit log archive to C:	emp



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.10
<p>
Get-HPOVAuditLogArchive

### Syntax
<p>
<pre><code>Get-HPOVAuditLogArchive [-Location] &lt;String&gt; [-ApplianceConnection] &lt;Object&gt; [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Use this Cmdlet to download the on appliance audit log.

### Parameters

-ApplianceConnection &lt;Object&gt;<p>
One or more Appliance Connection Objects, Connection ID, or Connection Name.  If omitted, all connected appliances will be processed.

<table><tbody><tr><td>Aliases</td><td>Appliance</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(${Global:ConnectedSessions} | ? Default)</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 -Location &lt;String&gt;<p>
The full path to where the audit log will be saved to.  If omitted, current directory location will be used.

<table><tbody><tr><td>Aliases</td><td>save</td></tr><tr><td>Required?</td><td>true</td></tr><tr><td>Position?</td><td>named</td></tr><tr><td>Default value</td><td>(get-location).Path</td></tr><tr><td>Accept pipeline input?</td><td>false</td></tr><tr><td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td><td>False</td></tr></tbody></table>

 &lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None.  You cannot pipe objects to this Cmdlet.**_

 



### Return Values

_**The generated audit log File**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Get-HPOVAuditLogArchive c:	emp
</pre>
Save the Appliance audit log archive to C:	emp



### Related Links



***
<div align=right><a href="#Top">Top</a></div>
