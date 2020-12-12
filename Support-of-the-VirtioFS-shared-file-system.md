To share the host file system with Qemu, [QEMU with VirtioFS support](https://virtio-fs.gitlab.io) is required.

## Building Qemu with VirtioFS support

1. Download Qemu source code with VirtioFS support: `wget https://download.qemu.org/qemu-5.2.0.tar.xz`
1. Extract source code: `tar xvJf qemu-5.2.0.tar.xz`
1. `cd qemu-5.2.0`
1. `mkdir build && cd build`
1. Configure source code: `../configure --prefix=$PATH_TO_INSTALL_DIRECTORY --target-list=x86_64-softmmu`
1. Please check if VirtioFS and the VirtioFS daemon are activated
1. Build Qemu: `make -j 4`
1. Install Qemu: `make install`

## Enabling VirtioFS support

1. Prepare filesystem for the guest. For instance, create a directory in `/tmp`, which will be used as root directory within the guest. For instance: `mkdir /tmp/guestfs`
1. Start VirtioFS daemon and export the current working directory to the guest: `sudo virtiofsd --thread-pool-size=1 --socket-path=/tmp/vhostqemu -o source=/tmp/guestfs --daemonize &`
1. Give non-root-users access to the socket: `sudo chmod 777 /tmp/vhostqemu`
1. Start demo application: `qemu-system-x86_64 -enable-kvm -cpu host -display none -smp 1 -m 256M -serial stdio -kernel loader/target/x86_64-unknown-hermit-loader/debug/rusty-loader -initrd target/x86_64-unknown-hermit/debug/rusty_demo -chardev socket,id=char0,path=/tmp/vhostqemu -device vhost-user-fs-pci,queue-size=1024,chardev=char0,tag=root -object memory-backend-file,id=mem,size=256M,mem-path=/dev/shm,share=on -numa node,memdev=mem`

These commands mount the host directory `/tmp/guestfs` in the guest as `/root`. Per default `/root` is the working directory of the unikernel. At compile time, the working directory can be defined by setting the environment variable `HERMIT_WD`. In addition, the tag `root` in argument list of Qemu.

## Enabling DAX support

DAX mapping allows the unikernel to directly access the file contents from the hosts caches and a mapping area (_cache_) is shared between `virtiofsd` and Qemu.

The device section of the Qemu command line must be changed as follows: `qemu-system-x86_64 -enable-kvm -cpu host -display none -smp 1 -m 256M -serial stdio -kernel loader/target/x86_64-unknown-hermit-loader/debug/rusty-loader -initrd target/x86_64-unknown-hermit/debug/rusty_demo -chardev socket,id=char0,path=/tmp/vhostqemu -device vhost-user-fs-pci,queue-size=1024,chardev=char0,tag=root,cache-size=256M -object memory-backend-file,id=mem,size=256M,mem-path=/dev/shm,share=on -numa node,memdev=mem`

**Note:** Please check, that your compile Qemu with DAX support.