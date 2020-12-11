To share the host file system with Qemu, following components need to build:

* A QEMU with virtio-fs support
* The example virtio-fs daemon (virtiofsd)

## Building Qemu with virtue-fs support

1. Download source code with VirtioFS support: `wget https://download.qemu.org/qemu-5.2.0.tar.xz`
1. Extract source code: `tar xvJf qemu-5.2.0.tar.xz`
1. `cd qemu-5.2.0`
1. `mkdir build && cd build`
1. Configure source code: `../configure --prefix=$PATH_TO_INSTALL_DIRECTORY --target-list=x86_64-softmmu`
1. Please check if VirtioFS and the VirtioFS daemon are activated
1. Build Qemu: `make -j 4`
1. Install Qemu: `make install`
1. Start VirtioFS daemon and export the current working directory to the guest: `virtiofsd --thread-pool-size=1 --socket-path=/tmp/vhostqemu -o source=$(pwd)&`