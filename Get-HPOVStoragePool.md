<a name="top"></a>
#### <a href="#200">Library Version 2.00</a>
#### <a href="#120">Library Version 1.20</a>
#### <a href="#110">Library Version 1.10</a>

<a name="200"></a>
### <u>HP OneView 200 Library</u>

#### NAME

Get-HPOVStoragePool

#### SYNOPSIS

Retrieve Storage Pool resource(s).

#### SYNTAX

<pre><code> Get-HPOVStoragePool [[-Name] &lt;String&gt;] [[-StorageSystem] &lt;Object&gt;] [[-ApplianceConnection] &lt;Object&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of storage pools (i.e. CPG's) from discovered and managed storage systems.

#### PARAMETERS


`-Name [<String>]`

	Aliases [-PoolName, -Pool] 

  
 The name of the specific storage pool resource to be returned.  All storage pool resources will be returned if omitted. 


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
<td>false</td></tr></tbody></table>


`-StorageSystem [<Object>]`

	The name or Storage System object of the specific storage system to return storage pool resource from.  Can be combined with the PoolName parameter to single out a specific storage pool in a specific storage system. 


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
<td>true (ByValue)</td></tr>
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
_**HPOneView.Storage.Pool [System.Management.Automation.PSCustomObject]**_
 <p> Single Storage Pool resource
 <p> _**System.Array**_
 <p> Multiple Storage Pool resources
 <p> _**The matching storage pool resources.**_
 <p> <p>
#### RELATED LINKS

* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStoragePool
Status Name     Storage System    Storage Domain Drive Type RAID  Total          Allocated   Free           
------ ----     --------------    -------------- ---------- ----  --------       ----------- -------        
OK     FC_NO_DN ThreePAR7200-5706 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB 
OK     FC_NO_DN ThreePAR7200-2870 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB 


</pre>
Get all available storage pools.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStoragePool | format-list
Name             : FC_NO_DN
Status           : OK
Storage System   : ThreePAR7200-5706
Domain           : NoDomain
Drive Type       : FC
RAID             : RAID5
Total            : 1,048,576.00 GB
Allocated        : 22.13 GB
Free             : 1,048,553.88 GB
Volumes          : 0
Volume Templates : 0

Name             : FC_NO_DN
Status           : OK
Storage System   : ThreePAR7200-2870 
Domain           : NoDomain
Drive Type       : FC
RAID             : RAID5
Total            : 1,048,576.00 GB
Allocated        : 22.13 GB
Free             : 1,048,553.88 GB
Volumes          : 0
Volume Templates : 0



</pre>
Get all available storage pools, display using Format-List to see extended information.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myPool = Get-HPOVStoragePool -name "HP_CPG1"

</pre>
Return the storage pool resource(s) with the name "HP_CPG1"
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $myPools = Get-HPOVStoragePool

</pre>
Return all the storage pool resources
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVStoragePool -StorageSystem "HP_3PAR_1"

</pre>
Returns all managed storage pool resources on the storage system "HP_3PAR_1"
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVStoragePool -poolName "HP_CPG1" -systemName "HP_3PAR_1"

</pre>
Returns the storage pool resource "HP_CPG1" on the storage system "HP_3PAR_1"

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="120"></a>
### <u>HP OneView 120 Library</u>

#### NAME

Get-HPOVStoragePool

#### SYNOPSIS

Retrieve Storage Pool resource(s).

#### SYNTAX

<pre><code> Get-HPOVStoragePool [[-poolName] &lt;String&gt;] [[-storageSystem] &lt;Object&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of storage pools (i.e. CPG's) from discovered and managed storage systems.

#### PARAMETERS


`-poolName [<String>]`

	The name of the specific storage pool resource to be returned.  All storage pool resources will be returned if omitted. 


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
<td>false</td></tr></tbody></table>


`-storageSystem [<Object>]`

	The name or Storage System object of the specific storage system to return storage pool resource from.  Can be combined with the PoolName parameter to single out a specific storage pool in a specific storage system. 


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
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	Aliases['report'] 

 This parameter is deprecated. 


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
<td>False </td></tr>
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
_**HPOneView.Storage.Pool [System.Management.Automation.PSCustomObject]**_
 <p> Single Storage Pool resource
 <p> _**System.Array**_
 <p> Multiple Storage Pool resources
 <p> _**The matching storage pool resources.**_
 <p> <p>
#### RELATED LINKS

* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> Get-HPOVStoragePool
Status Name     Storage System    Storage Domain Drive Type RAID  Total          Allocated   Free           
------ ----     --------------    -------------- ---------- ----  --------       ----------- -------        
OK     FC_NO_DN ThreePAR7200-5706 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB 
OK     FC_NO_DN ThreePAR7200-2870 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB 


</pre>
Get all available storage pools.
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> Get-HPOVStoragePool | format-list
Name             : FC_NO_DN
Status           : OK
Storage System   : ThreePAR7200-5706
Domain           : NoDomain
Drive Type       : FC
RAID             : RAID5
Total            : 1,048,576.00 GB
Allocated        : 22.13 GB
Free             : 1,048,553.88 GB
Volumes          : 0
Volume Templates : 0

Name             : FC_NO_DN
Status           : OK
Storage System   : ThreePAR7200-2870 
Domain           : NoDomain
Drive Type       : FC
RAID             : RAID5
Total            : 1,048,576.00 GB
Allocated        : 22.13 GB
Free             : 1,048,553.88 GB
Volumes          : 0
Volume Templates : 0



</pre>
Get all available storage pools, display using Format-List to see extended information.
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> $myPool = Get-HPOVStoragePool -name "HP_CPG1"

</pre>
Return the storage pool resource(s) with the name "HP_CPG1"
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> $myPools = Get-HPOVStoragePool

</pre>
Return all the storage pool resources
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVStoragePool -StorageSystem "HP_3PAR_1"

</pre>
Returns all managed storage pool resources on the storage system "HP_3PAR_1"
 
<pre>-------------------------- EXAMPLE 6 --------------------------
        
PS C:\> Get-HPOVStoragePool -poolName "HP_CPG1" -systemName "HP_3PAR_1"

</pre>
Returns the storage pool resource "HP_CPG1" on the storage system "HP_3PAR_1"

            
            

***
<div align=right><a href="#Top">Top</a></div>



<a name="110"></a>
### <u>HP OneView 110 Library</u>

#### NAME

Get-HPOVStoragePool

#### SYNOPSIS

Retrieve Storage Pool resource(s).

#### SYNTAX

<pre><code> Get-HPOVStoragePool [[-poolName] &lt;String&gt;] [[-storageSystem] &lt;Object&gt;] [[-List] &lt;SwitchParameter&gt;]  [&lt;CommonParameters&gt;]</code></pre>

#### DESCRIPTION

Obtain a collection of storage pools (i.e. CPG's) from discovered and managed storage systems.

#### PARAMETERS


`-poolName [<String>]`

	The name of the specific storage pool resource to be returned.  All storage pool resources will be returned if omitted. 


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
<td>false</td></tr></tbody></table>


`-storageSystem [<Object>]`

	The name or Storage System object of the specific storage system to return storage pool resource from.  Can be combined with the PoolName parameter to single out a specific storage pool in a specific storage system. 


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
<td>false</td></tr></tbody></table>


`-List [<SwitchParameter>]`

	 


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
<td>False </td></tr>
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
 <p> Single Storage Pool resource
 <p> _**System.Array**_
 <p> Multiple Storage Pool resources
 <p> _**The matching storage pool resources.**_
 <p> <p>
#### RELATED LINKS

* [Add-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Add-HPOVStoragePool) 
* [Remove-HPOVStoragePool] (https://github.com/HewlettPackard/POSH-HPOneView/wiki/Remove-HPOVStoragePool)


#### EXAMPLES
        
<pre>-------------------------- EXAMPLE 1 --------------------------
        
PS C:\> $myPool = Get-HPOVStoragePool -name "HP_CPG1"

</pre>
Return the storage pool resource(s) with the name "HP_CPG1"
 
<pre>-------------------------- EXAMPLE 2 --------------------------
        
PS C:\> $myPools = Get-HPOVStoragePool

</pre>
Return all the storage pool resources
 
<pre>-------------------------- EXAMPLE 3 --------------------------
        
PS C:\> Get-HPOVStoragePool -StorageSystem "HP_3PAR_1"

</pre>
Returns all managed storage pool resources on the storage system "HP_3PAR_1"
 
<pre>-------------------------- EXAMPLE 4 --------------------------
        
PS C:\> Get-HPOVStoragePool -poolName "HP_CPG1" -systemName "HP_3PAR_1"

</pre>
Returns the storage pool resource "HP_CPG1" on the storage system "HP_3PAR_1"
 
<pre>-------------------------- EXAMPLE 5 --------------------------
        
PS C:\> Get-HPOVStoragePool -List
Status Name     Storage System    Storage Domain Drive Type RAID  Total          Allocated   Free           Volumes Volume Templates
------ ----     --------------    -------------- ---------- ----  --------       ----------- -------        ------- ----------------
OK     FC_NO_DN ThreePAR7200-5706 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB       0                2
OK     FC_NO_DN ThreePAR7200-2870 NoDomain       FC         RAID5 1,048,576.00GB 22.13GB     1,048,553.88GB       8                1


</pre>
Get all available storage pools, and display a report.

            
            

***
<div align=right><a href="#Top">Top</a></div>


