* For advanced guys who want a quick start, i would like to recommend to check [Quick Start with Docker](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools#quick-start-with-dockerfile).
* For how to build the `rpc-frmwrk`, please refer to this [article](https://github.com/zhiming99/rpc-frmwrk/wiki/How-to-manually-build-RPC-frmwrk).
* After a successful installation, the installation may have a prefix `/usr/local` for example. And you may want to config the `rpc-frmwrk` by running `python3 /usr/local/bin/rpcf/rpcfg.py`. The `rpcfg.py` is a GUI configuration tool. It will setup the communication settings and other information for the server and the client. The detailed information about this tool can be found [here](https://github.com/zhiming99/rpc-frmwrk/tree/master/tools/README.md). Note that, if you run `rpcfg.py` from the source tree, it will update the configuration files on the source tree instead. And the next `make install` will overwrite the configuration files under the system directory with the configurations from the source tree.
* Now we are ready to get the whole things to run:
   * On the server side, start the deamon by running `rpcrouter -dr 2`
   * And then run `/usr/local/bin/rpcf/ifsvrsmk`
   * On the client side, start the daemon by running `rpcrouter -dr 1`
   * And then run `/usr/local/bin/rpcf/ifclismk`

* Note this `HelloWorld` is for `rpc-frmwrk` test, but not the RPC program you are supposed to write. For the true `HelloWorld` program, please refer to [`The True HelloWorld`](https://github.com/zhiming99/rpc-frmwrk/blob/master/docs/Tut-HelloWorld_cn-1.md)


