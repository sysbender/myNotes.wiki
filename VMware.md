# reference

https://www.youtube.com/watch?v=EEa2W31YF_A&ab_channel=JasonMeers-VMware-LeadArchitect

#  setup
## hardware 
### IBM X3300 M4, NVIDIA Grid K2

configure BIOS : use built-in video card,  config IMM IP and save network configuration

## Grid K2

virtual GPU 
* K280Q - 4G 
* K260Q - 2G
* K240Q - 1G
* K220Q - 512M
* K200  - 256M

## ESXi 
6.5 U3 with Lenovo custom ISO

### install grid manager on ESXi
* download and unzip grid K2 driver from NVIDIA.
* upload the rib file to ESXI datastore/folder.
* place ESXi into maintenance mode.
* install update from ssh/cli : esxcli software vib install -v /vmfs/volumes/DS_EVO500G/software/NVIDIA-vGPU-kepler-VMware_ESXi_6.5_Host_Driver_367.134-1OEM.650.0.0.4598673.vib 
* run : nvidia-smi
### install vcenter
https://www.youtube.com/watch?v=gdwZb17H0t8&ab_channel=sysadmintutorials

* download VCSA 6.5 update 3 : VMware-VCSA-all-6.5.0-14020092
* unzip and run installer.
* create VM and then use the default SSO setup.
* log into Vsphere management site: vcenter65:5480 
* log into vsphere client - html5 mode, add host to the vcenter
* 

## configure GPU
in vcenter, 
* select host > configure > hardware > graphics
for both
* "Grapics device" - per device
* "host graphics" - per host
* select  edit > select "Shared Direct" > OK



 


