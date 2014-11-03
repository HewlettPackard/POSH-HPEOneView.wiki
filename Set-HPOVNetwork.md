<a name="1.10"></a>

### <u>HP OneView 1.10 Library</u>

#### NAME

Set-HPOVNetwork

#### SYNOPSIS


Set-HPOVNetwork [-network] <Object> [[-Name] <string>] [[-Purpose] <string>] [[-typicalBandwidth] <int>] [[-maximumBandwidth] <int>] [-smartLink <bool>] [-privateNetwork <bool>] [<CommonParameters>]

Set-HPOVNetwork [[-Name] <string>] [[-typicalBandwidth] <int>] [[-maximumBandwidth] <int>] [[-linkStabilityTime] <int>] [[-autoLoginRedistribution] <bool>] [[-managedSan] <Object>] [<CommonParameters>]


#### SYNTAX
<pre><code>
Set-HPOVNetwork [-network] &lt;Object&gt; [[-Name] &lt;string&gt;] [[-Purpose] &lt;string&gt;] [[-typicalBandwidth] &lt;int&gt;] [[-maximumBandwidth] &lt;int&gt;] [[-smartLink] &lt;bool&gt;] [[-privateNetwork] &lt;bool&gt;] [&lt;CommonParameters&gt;]
</code></pre> <pre><code>
Set-HPOVNetwork [[-Name] &lt;string&gt;] [[-typicalBandwidth] &lt;int&gt;] [[-maximumBandwidth] &lt;int&gt;] [[-linkStabilityTime] &lt;int&gt;] [[-autoLoginRedistribution] &lt;bool&gt;] [[-managedSan] &lt;Object&gt;] [&lt;CommonParameters&gt;]
</code></pre>

#### DESCRIPTION


#### PARAMETERS
`-Name [<string>]`

 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-Purpose [<string>]`

 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-autoLoginRedistribution [<bool>]`

 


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
<td>5</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-linkStabilityTime [<int>]`

 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-managedSan [<Object>]`

 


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
<td>6</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-maximumBandwidth [<int>]`

 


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
<td></td></tr></tbody></table>

 `-network <Object>`

 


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
<td>0</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-privateNetwork [<bool>]`

 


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
<td>Named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-smartLink [<bool>]`

 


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
<td>Named</td></tr>
<tr>
<td>Default value</td>
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `-typicalBandwidth [<int>]`

 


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
<td>&lt;none&gt; </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>false</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td></td></tr></tbody></table>

 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS

_System.Object_

    

#### OUTPUTS

_System.Object_
#### RELATED LINKS
* _None._

#### EXAMPLES
        
<pre><code>
        
 

</pre></code>


            
            
***
<div align=right><a href="#Top">Top</a></div>

