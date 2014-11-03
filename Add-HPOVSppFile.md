<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Add-HPOVSppFile

#### SYNOPSIS

Upload new SPP Baseline to appliance firmware repository.

#### SYNTAX
<pre><code>
Add-HPOVSppFile [-sppFile] &lt;String&gt; [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION
This cmdlet provides the ability to upload a new SPP Baseline into the appliance.  It will return after the upload has completed but before the SPP file has been imported into the firmware repository.

#### PARAMETERS
`-sppFile <String>`

The full path and file name of the SPP file.  The function returns an error if the file path cannot be validated. 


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

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_None.  You cannot pipe objects to this cmdlet._

#### OUTPUTS

_System.Management.Automation.PSCustomObject_

    The progress of uploading the file to the appliance, and completion result.

    

#### RELATED LINKS

* [Get-HPOVSppFile] (https://github.com/HewlettPackard/POSH-HPOneView/Get-HPOVSppFile)

#### EXAMPLES
        
<pre><code>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVSppFile "C:\Users\me\Documents\SPP2012060B.2012_0525.1.iso"

</pre></code>
Upload SPP ISO into appliance.

            
            
***
<div align=right><a href="#Top">Top</a></div>

