For `docker` users and impatient users, [here](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile) is an alternative approach for quick start.

## Prepare the building environment
1. automake tools to install on a typical clean Ubuntu desktop, including `autoconf, shtool, libtool, automake`
2. C/C++ related tools, including `gcc, g++, bison, flex`
3. For Python support, On Ubuntu, `sip5-tools` are needed to install. While on Fedora, it is `sip5`. And `numpy` is also needed, which can be installed via `pip`.
4. Install development packages. On a `Fedora-33 platform`, for example, `dnf install jsoncpp-devel dbus-devel lz4-devel cppunit-devel openssl-devel krb5-devel krb5-libs python3-devel`. You can always rely on [Ubuntu Packages](https://github.com/zhiming99/rpc-frmwrk/blob/master/bldpkg/control.in) to get the complete set of development packages required for building `rpc-frmwrk` on Ubuntu or Debian systems. Or [Fedora Packages](https://github.com/zhiming99/rpc-frmwrk/blob/master/bldpkg/rpcf.spec.in) for Fedora and CentOS systems.
5. Of course, don't forget to install `git` to pull the source from Github.

## Building on an X86 host:
1. Checkout the source code from `https://github.com/zhiming99/rpc-frmwrk.git`.
2. Change to the source directory 
    * Run `libtoolize` to prepare a package to use libtool, 
    * Run `automake --add-missing` to generate the master `Makefile.in` and some other stuffs.
    * Run `autoreconf` to generate the `config.h.in`.
    * Run `autoconf` to generate the `configure` script.
3. Run `./configure` to generate all the makefile's. Be careful to figure out the correct `--build=` and `--host=` for cross-compile, or if your linux distribution supports multiarch build. Probably it will take you some time to find the right `target triplet`.
4. Run `make` to start building the whole project.
5. Run `make install` to install to the target system.
6. Run `make dist` to generate a distributable package.
## Building on an Raspberry PI:
* For the 3rd step, run `./configure --build=arm`, and the rest steps are the same as X86 host.
## Building on an X86 host for a Raspberry PI
The cross-compile is often a barrier for embedded developing. It is true here too. You may need to take some more time and effort to get through.

* Install the cross-compile tool-chain. I recommends to install a raspberry X86 VM as the build host if not yet, and it would save a lot of effort to install the cross-compile tool-chain by running `apt install cross-build-essential-armhf`.
* Setup a directory, say `rootfs` for all the required libraries and binaries for cross compile. The best web site would be a `raspbian` mirror where to find the libraries . My favorite mirror is [here](https://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/pool/main/), and you can find the fastest one for yourself.
* The required libraries includes:   
   `libdbus, libjsoncpp, libcppunit, liblz4, libssl, libkrb5, libgssapi_krb5`

* The libraries required indirectly:   
   `libsystemd, libgcrypt lzma, libgpg-error0`   

* Both the binary package and dev package are required, for example, you need both `libcppunit-1.14-0_1.14.0-3_armhf.deb` and `libcppunit-dev_1.14.0-3_armhf.deb`.   

* Unpack the deb package with the command like the following:   
    `dpkg --root=./rootfs -x libcppunit-1.14-0_1.14.0-3_armhf.deb ./rootfs`

* Run the command `./configure --build=arm --with-root=/home/pi/raspbian/rootfs` to generate all the makefile's

* When all the above are done you can proceed to build the `rpc-frmwrk`

* Good luck.