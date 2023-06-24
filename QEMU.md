

```
# create virtual disk
sudo emu-img create -f qcow2 alpine.qcow2 16G
# download OS iso image
curl -O https://nl.alpinelinux.org/alpine/v3.8/releases/x86_64/alpine-standard-3.8.0-x86_64.iso
# install VM
sudo qemu-system-x86_64 -boot d -cdrom /path/debian.iso -m 1024 -hda /path/myvm.qcow2
qemu-system-x86_64 \
    -enable-kvm `use hardware accelerated virtualization`\
    -m 2048 \
    -nic user,model=virtio \
    -drive file=alpine.qcow2,media=disk,if=virtio \
    -cdrom ../iso/alpine-standard-3.8.0-x86_64.iso `virtual CD`\
    -sdl  `Graphical display: spice, sdl`


# start VM
sudo qemu-system-x86_64 --enable-kvm -m 1024 -hda myvm.qcow2

```
* snapshot=on `read only disk image with guest writes stored in RAM`
* -nographic console=ttyS0
CTRL+ALT+G to exit 

# Running a full arm64 system stack under QEMU
http://cdn.kernel.org/pub/linux/kernel/people/will/docs/qemu/qemu-arm64-howto.html



