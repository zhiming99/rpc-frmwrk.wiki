* For how to build the `rpc-frmwrk`, please refer to this [article](https://github.com/zhiming99/rpc-frmwrk/wiki/How-to-build-%60rpc-frmwrk%60).
* Build the [helloworld](https://github.com/zhiming99/rpc-frmwrk/blob/master/test/helloworld) project on your Linux machine.
* Link the [`driver.json`](https://github.com/zhiming99/rpc-frmwrk/blob/master/ipc/driver.json) and the objects description file [`hwdesc.json`](https://github.com/zhiming99/rpc-frmwrk/blob/master/test/helloworld/hwdesc.json) under `test/debug`
* for IPC, type the following commands:
   * `LD_LIBRARY_PATH=./ ./hwsvrsmk`
   * `LD_LIBRARY_PATH=./ ./hwclismk` 
   * Make sure in the hwdesc.json, the property `ProxyPortClass` is set to `DBusLocalPdo`
* In case you are running without X, you need first get the dbus environment setup first. If you don't want to bother, start a terminal and run the following command:
   * `dbus-run-session bash`
   * run all the helloworld binaries from this shell or its forks.
   * if your dbus version is old, you may need to set the environment manually following [this artical](https://www.cnblogs.com/chutianyao/p/3770627.html)
* For RPC, you need to build the [router](https://github.com/zhiming99/rpc-frmwrk/blob/master/test/router) project first. And then make sure the `hwdesc.json` has the right ip address specified. Besides `hwdesc.json`, you also need to have a link to [`router.json`](https://github.com/zhiming99/rpc-frmwrk/blob/master/test/router/router.json) under the working directory, say, `test\debug` and then run the following commands on the client side and server side respectively
   * `LD_LIBRARY_PATH=./ ./hwsvrsmk; LD_LIBRARY_PATH=./ ./rpcrouter -r 2`
   * `LD_LIBRARY_PATH=./ ./rpcrouter -r 1; LD_LIBRARY_PATH=./ ./hwclismk`
   * Make sure in the hwdesc.json, the property `ProxyPortClass` is `DBusProxyPdo`

* If you want the clients from remote and local to access the server at the same time, you can just follow the RPC setup.
* `rpcrouter`'s option 2 is to run on the server side and option 1 is to run on the client side. If you want both side to host some object server, you can use `rpcrouter -r 3` for this purpose.