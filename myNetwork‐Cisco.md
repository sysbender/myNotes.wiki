stack
* select master switch - lower mac, or high priority

``` show switch
switch 2 priority 2 # (1-15)
reload

show switch stack-ring speed
show switch stack-ports
show switch neighbors
show switch detail
reload slot 3  # reload switch 3

# remove a switch
no switch 2 provision

# renumber and reboot
switch 1 renumber 3

# clear config before join the stack
del vlan.dat
write erase
show startup-config  # make sure no config

# from master switch go to slave switch 
session 2
exit
session 3
exit

```

ether channel 

```
show etherchannel summary

```