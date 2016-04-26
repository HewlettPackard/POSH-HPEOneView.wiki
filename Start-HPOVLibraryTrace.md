<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Start-HPOVLibraryTrace

#### SYNOPSIS

Start an HPOV Library Verbose Trace.

#### SYNTAX

<pre><code> Start-HPOVLibraryTrace [[-Location] &lt;String&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will assist the user in setting up the PowerShell environment to generate and capture Verbose output from HPOV Library Cmdlets.  Once this Cmdlet has been executed, the prior HPOV Cmdlets can be executed, without the need of using the `-Cerbose` switch.

Cmdlet output will be captured using the built-in Microsoft PowerShell Start-Transcript provider.  A transcript trace file will be saved in either the current working directory, or specified using the `-Location` parameter.

Use the Stop-HPOVLibraryTrace to complete the verbose trace capture.

Please know that this Cmdlet is currently not supported in the Windows PowerShell ISE.

#### PARAMETERS


`-Location [<String>]`

	Specify the directory where the .trace file will be created.  A file with the following format will be created: 

  
 	'{Date}_HPOV__transcript.trace', where date is derived from `Get-Date -UFormat %y%m%d%H%M` 
  
 Default Value: (PWD).Path 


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
<td>(pwd).path </td></tr>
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
_**None.**_
 <p> <p>
#### RELATED LINKS

* [Stop-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Stop-HPOVLibraryTrace)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Start-HPOVLibraryTrace C:\Temp

</pre>
Start a new library trace, which will create a file in the `C:\Temp` directory.

            
            

***
<div align=right><a href="#Top">Top</a></div>


