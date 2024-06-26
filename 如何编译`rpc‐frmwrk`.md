首先，docker爱好者，或者急性子的用户可以参考[这篇文章](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile)用docker快速搭建一个`rpc-frmwrk`的运行环境。
## 另一种快速编译`rpc-frmwrk`的途径
1. 下载如下三个文件 [buildall-deb.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-deb.sh), [buildall-fed.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-fed.sh), 和[makerpcf.sh](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/makerpcf.sh)到同一个目录下.
2. 在debian或者ubuntu类的平台上执行命令`bash buildall-deb.sh`, 或者在fedora上执行命令`bash buildall-fed.sh`。

## 硬核编译`rpc-frmwrk`的方法
### 搭建编译环境
1. 安装`automake`工具。具体到ubuntu系统, 工具软件包有`autoconf, shtool, libtool, automake`等， fedora系统上，软件包的名字相同。
2. 安装各种编译器，如`gcc, g++, bison, flex`
3. 支持Python用到的软件包, ubuntu上是`python3-dev`和`sip-dev`，fedora上，名字略有不同，`python3-devel`和`sip`。还包括`pip`, `numpy` `wheel`这几个重要的python包.
4. 支持Java用到的软件包, 有`openjdk-8`，`swig`和命令行工具`libcommons-cli-java`
5. 支持JS用到的软件包有`npm`.
6. 安装其他开发工具包. 你可以上边提到的`buildall-deb.sh`或者`buildall-fed.sh`文件中获得完整的安装包列表。
7. 从`https://github.com/zhiming99/GmSSL.git`下载GMSSL并按照[说明书](https://github.com/zhiming99/GmSSL/blob/master/README.md)，编译安装GMSSL.
8. 从`https://github.com/zhiming99/rpc-frmwrk.git`下载`rpc-frmwrk`的代码树。
9. Setup the building tools in the source root directory.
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
