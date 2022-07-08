The scenario using libev is to poll the dbus connection handle and process the dbus events in `rpc-frmwrk`.
After some tests, I find I cannot put `libev` in a multi-threaded environment as the rpc-frmwrk flawlessly.   
The reason is as follows,
* `libev` requires an external lock, say `lock_a` to protect the loop data structures, such as watches, from being modified (add/del/update) by other threads, even when it calls into the callbacks provided by the client.
* `dbus` has to acquire connection lock, say, `lock_b` in many of its API functions.
* When `libev` processes the pending events, for example, a `DBusWatch`, the code would have a lock acquiring sequence, like, `lock_a, ..., lock_b ...`
* At the same time, a thread other than the `mainloop` thread, would like to call `dbus_bus_request_name`, for example, which will first acquire `lock_b` and then calls the `rpc-frmwrk` to add a timer to the `mainloop`, and the `rpc-frmwrk`, in turn, try to acquire `lock_a` before adding the watch. and thus, a lock sequence `lock_b... lock_a...` happens.
* The two threads are now trapped in a deadlock.
* Suggestion: libev should release the lock_a when it calls into a client callback.
