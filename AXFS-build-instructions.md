## Introduction

AXFS (Advanced XIP Filesystem) is not a widely used filesystem, so your Linux distribution will not ship any utility to generate it.

Neither Yocto is used to deal with it. The [Yocto build instructions](https://github.com/baltoboard/meta-rza1/wiki/Yocto-build-instructions) generate only three type of images: cpio, ext2 and tar.bz2.

To generate an AXFS got through the following steps

## AXFS utility

Clone the source code

     git clone https://code.google.com/p/axfs/

Compile the utility

    cd axfs/mkfs.axfs-legacy
    make

Copy the utility somewhere in your $PATH folders

    cp mkfs.axfs /usr/local/bin

## Generate your AXFS

Go somewhere in your workspace and create e teporary directory

    mkdir tmp_tootfs

Extract the tar.bz2 image previously geneareted

    cd tmp_tootfs
    tar xvf <your_build_directory>/tmp/deploy/images/balto-xip/balto-directfb-demo-image-balto-xip.tar.bz2
    cd ..

Generate your AXFS

    mkfs.axfs -a tmp_tootfs rootfs.bin