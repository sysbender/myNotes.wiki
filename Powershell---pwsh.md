

master class

Get-Process note* | Select-Object -Property name , @{name='procid'; expression={$_.id}}

# put powershell to work



## objects
* properties - read only, modifiable, exposed via parameters, 
* methods - can do , can do to the object, use parameters, exposed via cmdlets, 

###  action
select-object, 
sort-object, 
group-object, 
where-object, 
measure-object

get-member : list all the property and method

```
Get-Vegetable | select-object -First 1 -Property *

Get-Vegetable | select-object -Property Name -Unique

Get-Vegetable | select-object -Property Name -Unique -ExpandProperty Name

// sort  by internal value of enum
 Get-Vegetable | select name, Color, @{Name="ColorValue" ; expression={$_.color.value__}} | sort color

// group
 Get-Vegetable | Group-Object -Property color -NoElement

 Get-Vegetable | Group-Object -Property color | sort-object count | select -Last 1 -ExpandProperty group
// filter

 Get-Vegetable | Where-Object -Property color -eq yellow
 Get-Vegetable | Where-Object {$_.color -eq 'yellow'}
 Get-Vegetable | Where-Object {$psitem.color -eq 'yellow'}

// comparison operator
-eq  , -ceq  //case sensitive eq

 Get-Vegetable | where {$_.count -gt 10 -and $_.color -eq 'green'}


//
 measure-command { dir c:\windows\system32 -recurse -filter *.exe}
 measure-command { dir c:\windows\system32 -recurse | where {$_.Extension -eq '.exe'}}


 Get-Vegetable -RootOnly | Measure-Object -Property count -sum -Maximum


Get-Item C:\Windows\notepad.exe | Select-Object *

```



## pipeline



@{} // hash table
@() //array

foreach-object -Begin {}  -Process{} -End  {}

foreach enumerator  - not writing to pipeline
```
$numbers = 1..10
foreach($n in $numbers) {}

```




## parameter binding


## formatting system

## background jobs



# other
crash

get-process | get-member

# by value vs by propertyName

 Get-process  netb* |  Select-Object -Property name,  @{name='procid';expression={$_.Name}}

Get-Process | Where-Object { $_.Handles -gt 1000}  | Select-Object -Property handles, Name, id

## default pipeline output
* out-default
* out-host
* out-printer
* out-gridView
* Out-Null


