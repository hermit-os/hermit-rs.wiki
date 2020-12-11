To share the host file system with Qemu, following components need to build:

* A QEMU with virtio-fs support
* The example virtio-fs daemon (virtiofsd)

## Building Qemu with virtue-fs support

1. Download source code with virtio-fs support: `git clone https://gitlab.com/virtio-fs/qemu.git`
1. `cd qemu`
1. `mkdir build && cd build`
1. Configure source code: `../configure --prefix=$PATH_TO_INSTALL_DIRECTORY --target-list=x86_64-softmmu`
1. Please check if virtue-fs is activated
1. Build Qemu: `make -j 4`
1. Build Virtiofsd: `make -j 4 virtiofsd`
1. Install Qemu: `make install`
1. Install Virtiofsd: `cp virtiofsd $PATH_TO_INSTALL_DIRECTORY/bin`