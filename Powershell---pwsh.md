

master class

Get-Process note* | Select-Object -Property name , @{name='procid'; expression={$_.id}}

# techThoughts

##basic command
* get-command
* get-help
* get-member
* get-module

## pipeline


```shell
$psitme or $_ - is the current object
list all 
# get all available property
get-process notepad | format-list *    
#select property
get-process notepad | select-object name, id

# sort
get-process | sort-object cpu
#filter
get-process | where-object {$_.cpu -gt 50}
# filter home file with size
get-childitem -path $HOME | Where-object {$_.length -gt 300KB}


```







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
Get-Vegetable | select-object -First 1 -P# ## ### roperty *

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


# script

## parameter

```

Param(
[string]$LogName,
[string]$ComputerName = $env:computername,

)
```

## array
```
$arr = @()   # create an empty array
$arr += 100   # add an item
$arr = 1, 2, 3  # literal
$arr is [array]  # test type
$arr.count   # count
$arr[0]   # first
$arr[-1] #last
```


## hashtable, dictionary
```
$hash = @{Name="jeff"; Version=$PSVersionTable.PSVersion}

# ordered hashtable

# splatting
$params = @{
Computername = 'server01'
Verbose = $True
}
Get-CimInstance @params   # use @ to refer
```


## string

```
$s.length
$s.ToUpper()
$s.Substring.OverloadDefinitions


```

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


