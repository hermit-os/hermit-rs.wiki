With the support of [KubeVirt](https://kubevirt.io), RustyHermit is able to run on [Kubernetes](https://kubernetes.io), also known as K8S.
The following steps show how to deploy our [small web server](https://github.com/hermitcore/rusty-hermit/tree/master/examples/httpd) on a K8S cluster.

At first, we have to build the server. The support of DHCP must be activated and also the activation of VGA is useful to debug log messages. Consequently, `httpd` should be created with the command `cargo build --manifest-path examples/httpd/Cargo.toml --no-default-features --features pci,acpi,smoltcp,vga,dhcpv4`.

Typically KubeVirt uses Qemu as hypervisor and a boot image for Qemu must be created.

* Creation of a file, which will represent the virtual disk. With the command `dd if=/dev/zero of=disk.img bs=1k count=1M`, a file will be created, which represents a disk with a size of 1GB.
* Boot partition creation: `echo ',,,*;' | sfdisk disk.img`
* Formating of virtual disk: `mkfs.ext2 -F -E offset=1048576 disk.img`
* Create device maps from partition tables: `kpartx -a -v disk.img`
* `kpartx` creates typically the device `/dev/loop0`. If `loop0` is already in use, `kpartx` is able to use another number. This depends on your local system. After the creation of the loop device, the device is mount able by `mount /dev/mapper/${LOOP_NAME}p1 /mnt/`
* Installing the boot loader [grub](https://www.gnu.org/software/grub/): `grub-install --root-directory=/mnt --locales= --themes= --fonts= --no-floppy --modules="normal part_msdos ext2 multiboot biosdisk" loop0`
* Copy the RustyHermit application to the boot directory of the disk: `cp target/x86_64-unknown-hermit/release/httpd /mnt/boot/`
* Copy the boot loader to the boot directory: `cp loader/target/x86_64-unknown-hermit-loader/release/rusty-loader /mnt/boot/loader`
* Creation of a grub configuration file at `/mnt/boot/grub/grub.cfg` with following content:

>     default=0
>     timeout=0
>     menuentry "httpd" {
>         multiboot --quirk-bad-kludge /boot/loader
>         module /boot/httpd
>         boot
>     }

* Unmount virtual disk: `umount /mnt`
* Detach loop device: `kpartx -d disk.img`
* Convert disk image to the qcow2 format: `qemu-img convert -f raw -O qcow2 disk.img disk.qcow2`
