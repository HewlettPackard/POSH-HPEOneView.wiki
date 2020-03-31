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
Enable-HPOVMSDSC

### Syntax
<p>
<pre><code>Enable-HPOVMSDSC [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Using this Cmdlet will create and/or modify UseMSDSC (REG_DWORD) located at HKCU:\Software\Hewlett-Packard\HPOneView, to 1 (True).  By enabling support, the module will overload Write-Host, and instead issue Write-Verbose commands.

Use Disable-HPOVMsDSC to disable support.

### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this Cmdlet.**_

 



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Enable-HPOVMSDSC</pre>
Configures Registry value to overload Write-Host, which then uses Write-Verbose.



### Related Links

* [Disable-HPOVMSDSC](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVMSDSC)
* [Online: ](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Online: )


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.20
<p>
Enable-HPOVMSDSC

### Syntax
<p>
<pre><code>Enable-HPOVMSDSC [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Using this cmdlet will create and/or modify UseMSDSC (REG_DWORD) located at HKCU:\Software\Hewlett-Packard\HPOneView, to 1 (True).  By enabling support, the module will overload Write-Host, and instead issue Write-Verbose commands.

Use Disable-HPOVMsDSC to disable support.

### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Enable-HPOVMSDSC
</pre>
Configures Registry value to overload Write-Host, which then uses Write-Verbose.



### Related Links

* [Disable-HPOVMSDSC](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVMSDSC)


***
<div align=right><a href="#Top">Top</a></div>
 <a name="
"></a>

### <u>HPE OneView 
 Library</u>

## 4.10
<p>
Enable-HPOVMSDSC

### Syntax
<p>
<pre><code>Enable-HPOVMSDSC [&lt;CommonParameters&gt;]</code></pre>

### Description
<p>
Using this cmdlet will create and/or modify UseMSDSC (REG_DWORD) located at HKCU:\Software\Hewlett-Packard\HPOneView, to 1 (True).  By enabling support, the module will overload Write-Host, and instead issue Write-Verbose commands.

Use Disable-HPOVMsDSC to disable support.

### Parameters

&lt;CommonParameters&gt;

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)<p>

### Input Types

_**None. You cannot pipe objects to this cmdlet.**_

 



### Return Values

_**None.**_

 





### Examples

<pre> -------------------------- EXAMPLE 1 --------------------------<p>
Enable-HPOVMSDSC
</pre>
Configures Registry value to overload Write-Host, which then uses Write-Verbose.



### Related Links

* [Disable-HPOVMSDSC](https://github.com/HewlettPackard/POSH-HPOneView/wiki/Disable-HPOVMSDSC)


***
<div align=right><a href="#Top">Top</a></div>
