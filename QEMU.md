

```
# create virtual disk
sudo qemu-img create myvm.qcow2 16G
# download OS iso image

# install VM
sudo qemu-system-x86_64 -boot d -cdrom /path/debian.iso -m 1024 -hda /path/myvm.qcow2

# start VM
sudo qemu-system-x86_64 --enable-kvm -m 1024 -hda myvm.qcow2

```

CTRL+ALT+G to exit 




