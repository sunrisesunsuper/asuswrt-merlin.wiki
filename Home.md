Welcome to the asuswrt-merlin wiki!

When the Ubuntu installer has finished you can fire up terminal

[How to build asuswrt-merlin on Ubuntu](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Compile-Firmware-from-source-using-Ubuntu)




Fire up a terminal CTRL+ALT+T
Manually preparing the build environment
We are going to download some packages ( I am sure there are some you don't need, but this is how I got it working and you can delete Ubuntu afterward so who cares right ? )
Paste in:

'sudo apt-get install libtool-bin cmake libproxy-dev uuid-dev liblzo2-dev autoconf automake bash bison \
bzip2 diffutils file flex m4 g++ gawk groff-base libncurses-dev libtool libslang2 make patch perl pkg-config shtool \
subversion tar texinfo zlib1g zlib1g-dev git-core gettext libexpat1-dev libssl-dev cvs gperf unzip \
python libxml-parser-perl gcc-multilib gconf-editor libxml2-dev g++-multilib gitk libncurses5 mtd-utils \
libncurses5-dev libvorbis-dev git autopoint autogen sed build-essential intltool libelf1:i386 libglib2.0-dev \
xutils-dev lib32z1-dev lib32stdc++6 xsltproc gtk-doc-tools'

If you have Ubuntu x64 edition then you need lib32z1-dev and lib32stdc++6

'sudo apt-get install lib32z1-dev lib32stdc++6'

If you are ready, install these packages & make yourself a well deserved coffee or have a cold beer.

Now we are going to download RMerlin's hard work.

Note: a very detailed guide on how to download the source code can be found on this Wiki page.

Legacy 380.xx branch

'git clone https://github.com/RMerl/asuswrt-merlin'
Next Generation branch for the HND platform (RT-AC86u)

'git clone https://github.com/RMerl/asuswrt-merlin.ng'
Also you'll need the toolchains

'sudo ln -s ~/am-toolchains/brcm-arm-hnd /opt/toolchains'
With these command you will build your environment which you will need to work with.

Also at this point, if building for the HND platform you'll need to move on and follow some slightly different instructions as stated.

'sudo ln -s ~/asuswrt-merlin/tools/brcm /opt/brcm
sudo ln -s ~/asuswrt-merlin/release/src-rt-6.x.4708/toolchains/hndtools-arm-linux-2.6.36-uclibc-4.5.3 /opt/brcm-arm'
Adjust the PATH environment variable:

'export PATH=$PATH:/opt/brcm/hndtools-mipsel-linux/bin:/opt/brcm/hndtools-mipsel-uclibc/bin:/opt/brcm-arm/bin'
For the new HND platform (RT-AC86u):

'sudo ln -sf bash /bin/sh'

'echo "export LD_LIBRARY_PATH=$LD_LIBRARY:/opt/toolchains/crosstools-arm-gcc-5.3-linux-4.1-glibc-2.22-binutils-2.25/usr/lib" >> ~/.profile'

'echo "export TOOLCHAIN_BASE=/opt/toolchains" >> ~/.profile'

'echo "PATH=\$PATH:/opt/toolchains/crosstools-arm-gcc-5.3-linux-4.1-glibc-2.22-binutils-2.25/usr/bin" >> ~/.profile'

'echo "PATH=\$PATH:/opt/toolchains/crosstools-aarch64-gcc-5.3-linux-4.1-glibc-2.22-binutils-2.25/usr/bin" >> ~/.profile'
Set a few more symlinks:

'sudo mkdir -p /media/ASUSWRT/'
'sudo ln -s ~/asuswrt-merlin /media/ASUSWRT/asuswrt-merlin'
For HND platform (RT-AC86u):

'sudo ln -s ~/asuswrt-merlin.ng /media/ASUSWRT/asuswrt-merlin.ng'
Ready to build: manual approach
RT-N16
'cd ~/asuswrt-merlin/release/src-rt
make clean
make rt-n16'
RT-N66U & RT-AC66U
'cd ~/asuswrt-merlin/release/src-rt-6.x
make clean'
... then for RT-N66U
'make rt-n66u'
... and for RT-AC66U
'make rt-ac66u'
RT-AC56U & RT-AC68U
'cd ~/asuswrt-merlin/release/src-rt-6.x.4708
make clean'
... then for RT-AC56U
'make rt-ac56u'
... and for RT-AC68U
'make rt-ac68u'
for RT-AC86U
'cd ~/asuswrt-merlin.ng/release/src-rt-5.02hnd
make rt-ac86u'
Notes for Ubuntu 13.10 and later
If you want to build in Ubuntu 13.10, before you make clean / make [router], you might need to perform these steps due to the different version of autoconf.

This works to build 3.0.0.4_374.38_1.

NOTE: **For the new HND platform (RT-AC86u) routes will need to be changed accordingly, where asuswrt-merlin is stated change to asuswrt-merlin.ng

fix neon missing proxy.h
'cp /usr/include/proxy.h ~/asuswrt-merlin/release/src/router/neon/'
fix broken configure script for libdaemon
'cd ~/asuswrt-merlin/release/src/router/libdaemon
aclocal'
fix broken configure script for libxml2
'cd ~/asuswrt-merlin/release/src/router/libxml2
sed -i s/AM_C_PROTOTYPES/#AM_C_PROTOTYPES/g ~/asuswrt-merlin/release/src/router/libxml2/configure.in
aclocal'
fix broken configure script for libvorbis
'cd ~/asuswrt-merlin/release/src/router/libvorbis
aclocal'
Automated all-in-one script
Status: This has been tested on Ubuntu 12.04 and 14.04 and is known to work as of 2015-02-02.

The latest version can always be found at assarbad/build-asuswrt-merlin. Please report issues there as well.

On the landing page (above link) you will find a brief introduction on how to use the script as well as its status.