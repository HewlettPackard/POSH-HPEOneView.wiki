<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Add-HPOVStoragePool

#### SYNOPSIS

Add managed Storage Pools.

#### SYNTAX

<pre><code> Add-HPOVStoragePool [-StorageSystem] &lt;Object&gt; [-Pool] &lt;Array&gt; [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add new Storage Pools (i.e. HP 3PAR Common Provisioning Group [CPG]) for volumes to be provisioned from.  The Storage System must be imported prior to adding Storage Pools.

#### PARAMETERS


`-StorageSystem <Object>`

	Aliases: [Hostname, Name] 

 The IP Address or FQDN of the supported storage system to import a new or additional Storage Pools. 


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


`-Pool <Array>`

	Aliases: [PoolName, spName, CPG] 

 An array containing the name(s) of the specific storage pool resource(s) to be added during storage system import. 
  
 Example: $pools = "cpg1","cpg2" 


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
<td>2</td></tr>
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

  
 Specify one HPOneView.Appliance.Connection object or Name property value. If Resource object is provided via Pipeline, the ApplianceConnection property of the object will be used. 
  
 Default Value: ${Global:ConnectSessions} | ? Default 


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
<td>(${Global:ConnectedSessions} | ? Default) </td></tr>
<tr>
<td>Accept pipeline input?</td>
<td>true (ByPropertyName)</td></tr>
<tr>
<td>Accept wildcard characters?&nbsp;&nbsp;&nbsp; </td>
<td>false</td></tr></tbody></table>


 `<CommonParameters>`

This cmdlet supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, WarningVariable, OutBuffer, PipelineVariable, and OutVariable. For more information, see about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>)

#### INPUTS
_**HPOneView.Storage.System [System.Management.Automation.PSCustomObject]**_
 <p> Storage System resource object from Get-HPOVStorageSystem.
 <p>

#### OUTPUTS
_**HPOneView.Appliance.TaskResource [System.Management.Automation.PSCustomObject]**_
 <p> Async task resource.
 <p> _**System.Collections.ArrayList <HPOneView.Appliance.TaskResource>**_
 <p> Multiple async task resources.
 <p> _**Async Task(s) to monitor storage pool import.**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVStoragePool -StorageSystem "HP3PAR_1" -PoolName "HP_CPG1"

</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStorageSystem HP3PAR_1 | Add-HPOVStoragePool -PoolName "HP_CPG1"

</pre>
Using pipline operation, add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myPools = "cpg1","cpg2"
PS C:\> Add-HPOVStoragePool "HP3PAR_1" $myPools


</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Add-HPOVStoragePool

#### SYNOPSIS

Add managed Storage Pools.

#### SYNTAX

<pre><code> Add-HPOVStoragePool [-StorageSystem] &lt;Object&gt; [-poolName] &lt;Array&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add new Storage Pools (i.e. HP 3PAR Common Provisioning Group [CPG]) for volumes to be provisioned from.  The Storage System must be imported prior to adding Storage Pools.

#### PARAMETERS


`-StorageSystem <Object>`

	 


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


`-poolName <Array>`

	Aliases: [Pool, spName, CPG] 

 REQUIRED. An array containing the name(s) of the specific storage pool resource(s) to be added during storage system import. 
  
 Example: $pools = "cpg1","cpg2" 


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
<td>2</td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Storage System resource object from Get-HPOVStorageSystem.
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async task resource.
 <p> _**System.Array**_
 <p> Multiple async task resources.
 <p> _**Async Task(s) to monitor storage pool import.**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVStoragePool -StorageSystem "HP3PAR_1" -PoolName "HP_CPG1"

</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.  PoolName parameter data type will be converted from System.String to System.Array.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $myPools = "cpg1","cpg2"
PS C:\> Add-HPOVStoragePool "HP3PAR_1" $myPools


</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Add-HPOVStoragePool

#### SYNOPSIS

Add managed Storage Pools.

#### SYNTAX

<pre><code> Add-HPOVStoragePool [-StorageSystem] &lt;Object&gt; [-poolName] &lt;Array&gt;  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Add new Storage Pools (i.e. HP 3PAR Common Provisioning Group [CPG]) for volumes to be provisioned from.  The Storage System must be imported prior to adding Storage Pools.

#### PARAMETERS


`-StorageSystem <Object>`

	 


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


`-poolName <Array>`

	Aliases: [Pool, spName, CPG] 

 REQUIRED. An array containing the name(s) of the specific storage pool resource(s) to be added during storage system import. 
  
 Example: $pools = "cpg1","cpg2" 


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
<td>2</td></tr>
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
_**System.Management.Automation.PSCustomObject**_
 <p> Storage System resource object from Get-HPOVStorageSystem
 <p>

#### OUTPUTS
_**System.Management.Automation.PSCustomObject**_
 <p> Async task resource
 <p> _**Async Task to monitor storage pool import.**_
 <p> <p>
#### RELATED LINKS

* [Get-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Get-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool) 
* [Add-HPOVStorageSystem] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStorageSystem)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Add-HPOVStoragePool -StorageSystem "HP3PAR_1" -PoolName "HP_CPG1"

</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.  PoolName parameter data type will be converted from System.String to System.Array.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $myPools = "cpg1","cpg2"
PS C:\> Add-HPOVStoragePool "HP3PAR_1" $myPools


</pre>
Add the "HP_CPG1" Stroage Pool that is mananaged in the HP3PAR_1 Storage System.

            
            

***
<div align=right><a href="#Top">Top</a></div>


