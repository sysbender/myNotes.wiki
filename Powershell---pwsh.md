

master class

Get-Process note* | Select-Object -Property name , @{name='procid'; expression={$_.id}}

# put powershell to work

## pipeline

## objects
* properties - read only, modifiable, exposed via parameters, 
* methods - can do , can do to the object, use parameters, exposed via cmdlets, 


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


