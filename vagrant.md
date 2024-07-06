#   reference
vagrant 101 - by DevOps Journey
vagrant configuration - by Alex Braunton


# start Vagrant
building and managing VM

```
Vagrant.configure("2") do |config|
  config.vm.box ="bento/ubuntu-18.04"
  config.vm.hostname = "vm1"
  config.vm.network "private_network" , ip : "172.16.1.1"
end


```

windows 20h2

```
https://software-download.microsoft.com/db/Win10_20H2_English_x64.iso?t=fc67fc05-2fdc-4ed7-9f77-a47cf489e4a2&e=1639048579&h=302325407c003ca1e0024ec7ca2d9669
```

# network

1. create a empty folder
2. vigrant init
3. vagrant reload


## port forwarding

```
config.vm.box = ""
config.vm.network "forwarded_port" , guest : 80, host: 8888

```

## dynamic IP address
```
config.vm.network "private_network", type: "dhcp"
```
## static IP address

# multi-machine

```
config.vm.define "web1" do |web1|
  web1.vm.box = "ubuntu/trusty64"
end

config.vm.define "web2" do |web2|
  web2.vm.box = "ubuntu/trusty64"
end

```

## hyperv box
tar cvzf t.box ./t/*


