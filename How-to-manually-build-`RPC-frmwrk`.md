For `docker` users and impatient users, [here](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile) is an alternative approach for quick start.

## Prepare the building environment
1. Install the `automake` tools on a typical clean Ubuntu desktop box, including `autoconf, shtool, libtool, automake`
2. Install C/C++ related tools, including `gcc, g++, bison, flex`
3. For Python support, On Ubuntu for example, `python3-devel` and `sip5-tools` are required to install. And `pip`, `numpy` and `wheel` are needed as well.
4. For Java support, you need make sure `openjdk-8` or higher installed, and `swig` as well.
4. Install other development packages. On a `Fedora-33 platform`, for example, `dnf install jsoncpp-devel dbus-devel lz4-devel cppunit-devel openssl-devel krb5-devel krb5-libs`. You can always rely on packages listed in [Dockerfile](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/Dockerfile) to get a complete set of debian packages required for building `rpc-frmwrk` on Debian-like systems. Or [Fedora Packages](https://github.com/zhiming99/rpc-frmwrk/blob/master/bldpkg/rpcf.spec.in) for Fedora and CentOS systems.
5. Of course, don't forget to install `git` to pull the source from Github.
6. Clone GmSSL from `https://github.com/zhiming99/GmSSL.git` and build it following its document.
7. Clone the source code from `https://github.com/zhiming99/rpc-frmwrk.git`.
8. Setup the building tools in the source root directory.
    * Run `libtoolize` to prepare a package to use libtool, 
    * Run `automake --add-missing` to generate the master `Makefile.in` and some other stuffs.
    * Run `autoreconf` to generate the `config.h.in`.
    * Run `autoconf` to generate the `configure` script.
## Building on an X86 host:
1. Run `bash cfgsel -r` or `bash cfgsel -d` to generate makefiles for release/debug build. [`cfgsel`](https://github.com/zhiming99/rpc-frmwrk/blob/master/cfgsel) is a wrapper script of the well-know script `configure`, with some necessary building options.
2. Some of the features can be disabled if necessary on the target platform, including `gmssl`, `openssl`, `fuse3`, `auth`, `python`, `java`, and `testcases`. And you can append options to `cfgsel -[rd]` like `--disable-xxx` to disable each of the above features.
3. Run `make && make install` to build the whole project, and perform local installation.
4. Run `make deb` to build a debian package, for debian-like systems.
5. Run `make rpm` to build a rpm package, for fedora systems.

## Building on an Raspberry PI:
* Similiar to X86 build.
## Building on an X86 host for a Raspberry PI
The cross-compile is often a barrier for embedded developing. It is true here too. You may need to take some more time and effort to get through.
* First all, you want to make the build on a Debian/Ubuntu system, since Raspberry PI runs debian-like os.
* Setup the toolchain with the `Multiarch` support from the building debian system can save some efforts.
* Download the required deb packages with `apt`.
