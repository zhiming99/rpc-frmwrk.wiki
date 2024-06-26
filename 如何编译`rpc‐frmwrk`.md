首先，docker爱好者，或者急性子的用户可以参考[这篇文章](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile)用docker快速搭建一个`rpc-frmwrk`的运行环境。
## 另一种快速编译`rpc-frmwrk`的途径
1. 下载如下三个文件 [buildall-deb.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-deb.sh), [buildall-fed.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-fed.sh), 和[makerpcf.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/makerpcf.sh)到同一个目录下.
2. 在debian或者ubuntu类的平台上执行命令`bash buildall-deb.sh`, 或者在fedora上执行命令`bash buildall-fed.sh`。

## 硬核编译`rpc-frmwrk`的方法
### 搭建编译环境
1. Install the `automake` tools on a typical clean Ubuntu desktop box, including `autoconf, shtool, libtool, automake`
2. Install C/C++ related tools, including `gcc, g++, bison, flex`
3. For Python support, On Ubuntu for example, `python3-devel` and `sip5-tools` are required to install. And `pip`, `numpy` and `wheel` are needed as well.
4. For Java support, you need make sure `openjdk-8` or higher installed, and `swig` as well.
4. Install other development packages. On a `Fedora-33 platform`, for example, `dnf install jsoncpp-devel dbus-devel lz4-devel cppunit-devel openssl-devel krb5-devel krb5-libs`. You can always rely on packages listed in [Dockerfile](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/Dockerfile) to get a complete set of debian packages required for building `rpc-frmwrk` on Debian-like systems. Or [Fedora Packages](https://github.com/zhiming99/rpc-frmwrk/blob/master/bldpkg/rpcf.spec.in) for Fedora and CentOS systems.
5. Of course, don't forget to install `git` to pull the source from Github.
6. Clone GmSSL from `https://github.com/zhiming99/GmSSL.git` and build it following the [README](https://github.com/zhiming99/GmSSL/blob/master/README.md).
7. Clone the source code from `https://github.com/zhiming99/rpc-frmwrk.git`.
8. Setup the building tools in the source root directory.
    * Run `libtoolize` to prepare a package to use libtool, 
    * Run `automake --add-missing` to generate the master `Makefile.in` and some other stuffs.
    * Run `autoreconf` to generate the `config.h.in`.
    * Run `autoconf` to generate the `configure` script.
### Building on an X86 host:
1. Run `bash cfgsel -r` or `bash cfgsel -d` to generate makefiles for release/debug build. [`cfgsel`](https://github.com/zhiming99/rpc-frmwrk/blob/master/cfgsel) is a wrapper script of the well-know script `configure`, with some necessary building options.
2. `rpc-frmwrk` has made many features pluggable, which includes `gmssl`, `openssl`, `fuse3`, `auth`, `python`, `java`, `js` and `testcases`. By default, they are all enabled. If the target platform has limitation or is lack of some dependent packages for some features, you can use `bash cfgsel -[rd] --disable-xxx` to disable some of them. For example, `bash cfgsel -r --disable-fuse3 --disable-openssl`.
3. Run `make && make install` to build the whole project, and perform local installation.
4. Run `make deb` to build a debian package, for debian-like systems.
5. Run `make rpm` to build a rpm package, for fedora systems.
6. If your machine is powerful enough, append `-j n`(n is number of parallel tasks) to `make` command to boost the building speed.

### Building on an Raspberry PI:
* Similiar to X86 build.
