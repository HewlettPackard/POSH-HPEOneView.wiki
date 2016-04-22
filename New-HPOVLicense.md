<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

New-HPOVLicense

#### SYNOPSIS

Install license on the appliance

#### SYNTAX

<pre><code> New-HPOVLicense [-LicenseKey] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLicense [-File] &lt;String&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This Cmdlet will install licenses on the appliance.

#### PARAMETERS


`-LicenseKey <String>`

	Used for adding license keys one at a time, or if only a single license key needs to be added. 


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
<td>true (ByValue)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


`-File <String>`

	A text file with each license key on a new line that will be installed on the appliance. 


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


`-ApplianceConnection [<Object>]`

	Aliases [-Appliance] 

  
 Specify one HPOneView.Appliance.Connection object or Name property value. 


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
_**System.String**_
 <p> License key in String Format, from Get-Content or an Array of String.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The License resource just added to the apliance.
 <p>
#### RELATED LINKS

* [Get-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLicense) 
* [Remove-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $license = 'FC9E D9MA H9PA GTVZ C7B5 HWWB Y9JL KHPL B89H MZVU DXAU 9CSM GHTG L762 2F25 HJF9 KJVT D5TM EFVW TZNJ FGTM NQ6G 2P2J 9G82 ZJKZ EWLR VW8A Y5A4 N2SK H1MQ XJJL LUQH ZUWD 9ATC NJ79 CEJC 5S86 FC4X EKSZ X4CP XZLU FSXS FKS6 KKCE 4NMU FPN5 N82E Z2RX 3QTM EFQC 29JK 29MC "ORDER_101613 E1Y94A HP_OV_3yr_24x7_Supp_Phys_1_Svr_Lic EONEJTCDT4FJ"_35HZP-CYMTH-W414S-2DGKZ-S6MPH'
PS C:\> New-HPOVlicense $license -ApplianceConnection MyAppliance.domain.com


</pre>
Install license on the appliance connection.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVlicense -file c:\licenses.txt -ApplianceConnection MyAppliance.domain.com
Install licenses from a file.

PS C:\> GC C:\licenses.txt | New-HPOVlicense -ApplianceConnection MyAppliance.domain.com


</pre>
Install licenses read from a file by Get-Content.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

New-HPOVLicense

#### SYNOPSIS

Install license on the appliance

#### SYNTAX

<pre><code> New-HPOVLicense [-LicenseKey] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLicense [-File] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will install licenses on the appliance.

#### PARAMETERS


`-LicenseKey <String>`

	Used for adding license keys one at a time, or if only a single license key needs to be added. 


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


`-File <String>`

	A text file with each license key on a new line that will be installed on the appliance. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The License resource just added to the apliance.
 <p>
#### RELATED LINKS

* [Get-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLicense) 
* [Remove-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $license = "FC9E D9MA H9PA GTVZ C7B5 HWWB Y9JL KHPL B89H MZVU DXAU 9CSM GHTG L762 2F25 HJF9 KJVT D5TM EFVW TZNJ FGTM NQ6G 2P2J 9G82 ZJKZ EWLR VW8A Y5A4 N2SK H1MQ XJJL LUQH ZUWD 9ATC NJ79 CEJC 5S86 FC4X EKSZ X4CP XZLU FSXS FKS6 KKCE 4NMU FPN5 N82E Z2RX 3QTM EFQC 29JK 29MC `"ORDER_101613 E1Y94A HP_OV_3yr_24x7_Supp_Phys_1_Svr_Lic EONEJTCDT4FJ`"_35HZP-CYMTH-W414S-2DGKZ-S6MPH"
PS C:\> New-HPOVlicense $license


</pre>
Install license.  Please note that you will need to use the escape character to use the quotation marks for the comment field in the license key.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVlicense -file c:\licenses.txt

</pre>
Install licenses from a file

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

New-HPOVLicense

#### SYNOPSIS

Install license on the appliance

#### SYNTAX

<pre><code> New-HPOVLicense [-LicenseKey] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre> 

<pre><code> New-HPOVLicense [-File] &lt;String&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

This cmdlet will install licenses on the appliance.

#### PARAMETERS


`-LicenseKey <String>`

	Used for adding license keys one at a time, or if only a single license key needs to be added. 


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


`-File <String>`

	A text file with each license key on a new line that will be installed on the appliance. 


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
_**None.  You cannot pipe objects to this cmdlet.**_
 <p> <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> The License resource just added to the apliance.
 <p>
#### RELATED LINKS

* [Get-HPOVLicense] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVLicense)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $license = "FC9E D9MA H9PA GTVZ C7B5 HWWB Y9JL KHPL B89H MZVU DXAU 9CSM GHTG L762 2F25 HJF9 KJVT D5TM EFVW TZNJ FGTM NQ6G 2P2J 9G82 ZJKZ EWLR VW8A Y5A4 N2SK H1MQ XJJL LUQH ZUWD 9ATC NJ79 CEJC 5S86 FC4X EKSZ X4CP XZLU FSXS FKS6 KKCE 4NMU FPN5 N82E Z2RX 3QTM EFQC 29JK 29MC `"ORDER_101613 E1Y94A HP_OV_3yr_24x7_Supp_Phys_1_Svr_Lic EONEJTCDT4FJ`"_35HZP-CYMTH-W414S-2DGKZ-S6MPH"
PS C:\> New-HPOVlicense $license


</pre>
Install license.  Please note that you will need to use the escape character to use the quotation marks for the comment field in the license key.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> New-HPOVlicense -file c:\licenses.txt

</pre>
Install licenses from a file

            
            

***
<div align=right><a href="#Top">Top</a></div>


