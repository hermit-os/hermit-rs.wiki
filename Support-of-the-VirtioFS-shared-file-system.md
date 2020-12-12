To share the host file system with Qemu, [QEMU with VirtioFS support](https://virtio-fs.gitlab.io) is required.

## Building Qemu with VirtioFS support

1. Download the source code from the VirtioFS project: `git clone https://gitlab.com/virtio-fs/qemu.git`
1. `cd qemu`
1. Switch to the branch with VirtioFS and DAX support: `git checkout qemu5.0-virtiofs-dax` 
1. `mkdir build && cd build`
1. Configure source code: `../configure --prefix=$PATH_TO_INSTALL_DIRECTORY --target-list=x86_64-softmmu`
1. Please check if VirtioFS support is activated
1. Build Qemu: `make -j 4`
1. Install Qemu: `make install`

## Run Unikernel with VirtioFS support

1. Prepare filesystem for the guest. For instance, create a directory in `/tmp`, which will be used as root directory within the guest. For instance: `mkdir /tmp/guestfs`
1. Start VirtioFS daemon and export the current working directory to the guest: `sudo virtiofsd --thread-pool-size=1 --socket-path=/tmp/vhostqemu -o source=/tmp/guestfs --daemonize &`
1. Give non-root-users access to the socket: `sudo chmod 777 /tmp/vhostqemu`
1. Start demo application: `qemu-system-x86_64 -enable-kvm -cpu host -display none -smp 1 -m 256M -serial stdio -kernel loader/target/x86_64-unknown-hermit-loader/debug/rusty-loader -initrd target/x86_64-unknown-hermit/debug/rusty_demo -chardev socket,id=char0,path=/tmp/vhostqemu -device vhost-user-fs-pci,queue-size=1024,chardev=char0,tag=root -object memory-backend-file,id=mem,size=256M,mem-path=/dev/shm,share=on -numa node,memdev=mem`

These commands mount the host directory `/tmp/guestfs` in the guest as `/root`. Per default `/root` is the working directory of the unikernel. At compile time, the working directory can be defined by setting the environment variable `HERMIT_WD`. In addition, the tag `root` in argument list of Qemu. 

**Note:** In this example, the test to read `/etc/hostname` still fails because the directory `etc` isn't mounted within the quest.

## Enabling DAX support

DAX mapping allows the unikernel to directly access the file contents from the hosts caches and a mapping area (_cache_) is shared between `virtiofsd` and Qemu.

The device section of the Qemu command line must be changed as follows: `qemu-system-x86_64 -enable-kvm -cpu host -display none -smp 1 -m 256M -serial stdio -kernel loader/target/x86_64-unknown-hermit-loader/debug/rusty-loader -initrd target/x86_64-unknown-hermit/debug/rusty_demo -chardev socket,id=char0,path=/tmp/vhostqemu -device vhost-user-fs-pci,queue-size=1024,chardev=char0,tag=root,cache-size=256M -object memory-backend-file,id=mem,size=256M,mem-path=/dev/shm,share=on -numa node,memdev=mem`