stack
* select master switch - lower mac, or high priority

``` show switch
switch 2 priority 2 # (1-15)
reload

show switch stack-ring speed
show switch stack-ports

# remove a switch
no switch 2 provision

# renumber and reboot
switch 1 renumber 3

# clear config before join the stack
del vlan.dat
write erase
show startup-config  # make sure no config


```

ether channel 

```
show etherchannel summary

```