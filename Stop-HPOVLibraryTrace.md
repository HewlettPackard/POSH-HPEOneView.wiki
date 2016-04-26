<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Stop-HPOVLibraryTrace

#### SYNOPSIS

Stop HPOV Library Verbose Trace.

#### SYNTAX

<pre><code> Stop-HPOVLibraryTrace  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

After starting a Library Trace with the Start-HPOVLibraryTrace Cmdlet, the trace file is closed and can be used to analyze API calls and Cmdlet interactions.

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
_**None.  You cannot pipe objects to this Cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.IO.File**_
 <p> {filename}.trace file is generated in the location specified in the Start-HPOVLibraryTrace Cmdlet.
 <p>
#### RELATED LINKS

* [Start-HPOVLibraryTrace] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Start-HPOVLibraryTrace)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Stop-HPOVLibraryTrace

</pre>
Transcript stopped, output file is C:\Users\Administrator\1604251128_HPOV_transcript.trace

            
            

***
<div align=right><a href="#Top">Top</a></div>


