* For advanced guys who want a quick start, i would like to recommend to check [Quick Start with Docker](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile).
* For how to build the `rpc-frmwrk`, please refer to this [article](https://github.com/zhiming99/rpc-frmwrk/wiki/How-to-build-%60rpc-frmwrk%60).
* After a successful installation, under directory `/user/local` for example, you need to config the `rpcrouter` by typing `sudo python /usr/local/bin/rpcf/rpcfg.py`. It will setup the communication settings and other information for the servers and the clients. The detailed information about this tool can be found [here](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools/README.md). Note that, if you run rpcfg.py from the source tree, it will update the configuration files on the source tree instead. And the next `make install` will overwrite the configuration files under the system directory with the configurations from the source tree.
* Now we are ready to get the whole things to run:
   * On the server host, start the deamon by running `rpcrouter -dr 2`
   * And start another term and type `/usr/local/bin/rpcf/hwsvrsmk`
   * On the client host, start the daemon by running `rpcrouter -dr 1`
   * And start another term and type `/usr/local/bin/rpcf/hwclismk`
* In case you are running without X, you want to first make sure the dbus environment already setup. The quickest way is to start a terminal and run the following command:
   * `dbus-run-session bash`. 
   * and make sure to run all the `rpc-frmwrk` binaries from this shell or its forks.
   * if your dbus version is old, you may need to set the environment manually following [this artical](https://www.cnblogs.com/chutianyao/p/3770627.html)
   * Nowadays, Ubuntu `jammy` and Fedora 36 have dbus daemon running at startup, and therefore you can omit the above steps to setup dbus environment.

