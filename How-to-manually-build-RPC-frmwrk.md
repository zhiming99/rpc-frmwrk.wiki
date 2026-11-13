[中文](https://github.com/zhiming99/rpc-frmwrk/wiki/%E5%A6%82%E4%BD%95%E7%BC%96%E8%AF%91rpc%E2%80%90frmwrk)

For `docker` users and impatient users, [here](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/README.md#quick-start-with-dockerfile) is an alternative approach for quick start.
## General approach
* Ubuntu or Debian users download the files [`tools/buildall-deb.sh`](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-deb.sh) and [`tools/makerpcf.sh`](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/makerpcf.sh).
* Run `bash buildall-deb.sh` in the command line to build `rpc-frmwrk` with `autotools`.
* Run `bash buildall-deb.sh cmake` in the command line to build `rpc-frmwrk` with `cmake`.
* Fedora/Redhat users can download [`tools/buildall-fed.sh`](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-fed.sh) and `tools/makerpcf.sh`.
* Raspberry Pi users should download [`tools/buildall-rasp.sh`](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-rasp.sh) and [`tools/makerpcf-rasp.sh`](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/makerpcf-rasp.sh).
* With the required tools instaled, You can also switch to `vscode` to build the `rpcf-frmwrk`.
* Since `rpc-frmwrk` supports several languages, the build script will download development tools for each language, which will take a relatively long time over a slow connection.
* Trouble shooting: It often happens the build process could get stuck somewhere. Usually it is because of lack of package, or environment issue. And please don't panic. Most likely consulting an AI agent can quickly get the issue fixed. Or contact me with the information at the bottom.

## Hardcore building `rpc-frmwrk`
### Prepare the building environment
1. Install the `automake` tools on a typical clean Ubuntu desktop box, including `autoconf, shtool, libtool, automake`
2. Install C/C++ related tools, including `gcc, g++, bison, flex`
3. For Python support, On Ubuntu for example, `python3-devel` and `sip5-tools` are required to install. And `pip`, `numpy` and `wheel` are needed as well.
4. For Java support, you need make sure `openjdk-8` or higher installed, and `swig` as well. And for JS client support, `npm` is required. If the build platform is resource limited, you can disable `java` or `js`, to avoid installations of too many SDK and packags. There is a brief explanation in the following `buiding rpc-frmwrk` section.
4. Install other development packages. On a `Fedora-33 platform`, for example, `dnf install jsoncpp-devel dbus-devel lz4-devel cppunit-devel openssl-devel krb5-devel krb5-libs`. You can always rely on packages listed in [Dockerfile](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/Dockerfile) to get a complete set of debian packages required for building `rpc-frmwrk` on Debian-like systems. Or [Fedora Packages](https://github.com/zhiming99/rpc-frmwrk/blob/master/tools/buildall-fed.sh) for Fedora and CentOS systems.
5. Of course, don't forget to install `git` to pull the source from Github.
6. Clone GmSSL from `https://github.com/zhiming99/GmSSL.git` and build it following the [README](https://github.com/zhiming99/GmSSL/blob/master/README.md).BTW, if you are not planning to use GmSSL, you can append `--disable-gmssl` to the command `cfgsel` you will run later.
7. Clone the source code from `https://github.com/zhiming99/rpc-frmwrk.git`.
8. Setup the building tools in the source root directory.
    * Run `libtoolize` to prepare a package to use libtool, 
    * Run `automake --add-missing` to generate the master `Makefile.in` and some other stuffs.
    * Run `autoreconf` to generate the `config.h.in`, or `autoreconf --force --install` if LT_INIT error occurs.
    * Run `autoconf` to generate the `configure` script.
### Building on an AMD64 or X86 host:
1. Run `bash cfgsel -r` or `bash cfgsel -d` to generate makefiles for release/debug build. [`cfgsel`](https://github.com/zhiming99/rpc-frmwrk/blob/master/cfgsel) is a wrapper script of the well-know script `configure`, with some necessary building options.
2. `rpc-frmwrk` has made many features pluggable, which includes `gmssl`, `openssl`, `fuse3`, `krb5`, `python`, `java`, `js` and `testcases`. By default, they are all enabled. If the target platform has limitation or is lack of some dependent packages for some features, you can use `bash cfgsel -[rd] --disable-xxx` to disable some of them. For example, `bash cfgsel -r --disable-testcases --disable-krb5 --disable-java`. For current `rpc-frmwrk`, it is safe to disable `java` `testcases` and `krb5` without big side effect. Disabling `js` can cause monitor's web page unable to build. You can either disable `openssl` or `gmssl`, but cannot disable both. `python` and `fuse3` cannot be disabled now.
3. Run `make && make install` to build the whole project, and perform local installation.
4. Run `make deb` to build a debian package, for debian-like systems.
5. Run `make rpm` to build a rpm package, for fedora systems.
6. If your machine is powerful enough, append `-j n`(n is number of parallel tasks) to `make` command to boost the building speed.

### Building on an Raspberry PI:
* Similiar to X86 build.

### Cross Compile   
You can find a solution of cross compile at [RPC-frmwrk Development Tutorial - 9](https://github.com/zhiming99/rpc-frmwrk/blob/master/docs/Tut-HowToBuild_cn-9.md#%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91).

### Contact
If you encounter build issues and need help, you can contact via email: woodhead99@gmail.com or file an issue so that we can help on your issues.
