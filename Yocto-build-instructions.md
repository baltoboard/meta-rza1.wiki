## Prerequisites

A step-by-step comprehensive installation is explained in the [Yocto Project Quick Start](https://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#super-user).

The following lines have to be considered as an add-on that is RZ/A1 specific or that can facilitate your setup.

Here are the reference pages for setting up a Yocto building environment: [What You Need and How You Get It](https://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#yp-resources).

An additional requirement to crosscompile some DirectFB applications, is the command 'directfb-csource'. In Ubuntu 14.04, this command is provided by 'libdirectfb-dev' package:

    sudo apt-get install libdirectfb-dev

## Clone the source scripts

Clone yocto/poky git repository

    git clone git://git.yoctoproject.org/poky

Checkout proper tag, here we specify jethro

    cd poky
    git checkout remotes/origin/jethro -b jethro_rza1

Clone meta-openembedded git repository

    git clone git://git.openembedded.org/meta-openembedded

Checkout proper meta-openembedded branch

    cd meta-openembedded
    git checkout remotes/origin/jethro -b jethro_rza1
    # come back to the "poky" directory for next steps
    cd ..

Clone meta-qt5 git repository

    git clone http://github.com/meta-qt5/meta-qt5.git

Checkout proper meta-qt5 branch

    cd meta-qt5
    git checkout origin/jethro -b jethro_rza1
    # come back to the "poky" directory for next steps
    cd ..

Clone meta-rza1 layer:

    git clone http://github.com/baltoboard/meta-rza1

Checkout proper meta-rza1 branch

    cd meta-rza1
    git checkout origin/master -b my_branch
    # come back to the "poky" directory for next steps
    cd ..

Initialize build directory with a name:

    source oe-init-build-env <your_build_directory>

Your environment is setup and you can now run commands from the build directory.

## Environment configuration

Add meta-rza1 layer to bblayer configuration file by editing the conf/bblayers.conf file:

    # LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
    # changes incompatibly
    LCONF_VERSION = "6"
    
    BBPATH = "${TOPDIR}"
    BBFILES ?= ""
    
    BBLAYERS ?= " \
      <your_workspace_location>/poky/meta \
      <your_workspace_location>/poky/meta-yocto \
      <your_workspace_location>/poky/meta-yocto-bsp \
      <your_workspace_location>/poky/meta-openembedded/meta-oe \
      <your_workspace_location>/poky/meta-openembedded/meta-webserver \
      <your_workspace_location>/poky/meta-qt5 \
      <your_workspace_location>/poky/meta-rza1 \
      "

Edit local.conf file to specify the machine, location of source archives and package type (rpm, deb or ipk):

    [...]
    MACHINE ??= "balto-xip"
    [...]
    DL_DIR ?= "<your_download_directory_path>"

Please be careful about DL_DIR syntax. If you specify this option, it **MUST** be an absolute path as _$(TOPDIR)/myfolder_ or _/home/user/yocto_downloads_.

Here are the machines that are supported:

    MACHINE ??= "balto-xip"
    MACHINE ??= "balto"
    MACHINE ??= "rskrza1-xip"
    MACHINE ??= "rskrza1"

When buildinf for XIP the following settings are also needed

    TCLIBC ?= 'uclibc'
    DISTRO ?= 'poky-tiny'
    DISTRO_FEATURES_append += " directfb"
    DISTRO_FEATURES_remove += " pulseaudio"

We found that additional local.conf changes are needed for adding packages as libav. You can add the following line at the end of the file:

    [...]
    LICENSE_FLAGS_WHITELIST += "commercial"

Remember to add the following settings if you need build statistics

    INHERIT += "buildhistory"
    BUILDHISTORY_COMMIT = "1"

## Start building

Build Qt5 demo image:

    bitbake balto-qt5-demo-image

All the output files will be located in 

    <your_build_directory>/tmp/deploy/images/balto-xip/
