

master class

Get-Process note* | Select-Object -Property name , @{name='procid'; expression={$_.id}}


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