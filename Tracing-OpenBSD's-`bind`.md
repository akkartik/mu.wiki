## Step-Through Description
The [regression test] (https://github.com/openbsd/src/blob/5271000b44abe23907b73bbb3aa38ddf4a0bce08/regress/sys/kern/bind/bind.c) creates a socket that will use the UNIX internal domain (`AF_INET`) and a datagram communication protocol. The test enables port reuse on this socket with the `SO_REUSEPORT` option passed to `setsockopt` (see `man socket` and `man setsockopt` for details).

We call `bind` on the socket's file descriptor. In order to trace this call, we go to our [syscalls function assignment](https://github.com/openbsd/src/blob/master/sys/kern/syscalls.master#L222), which links 104 (`bind`) to `sys_bind`. `sys_bind`, found in [uipc_syscalls.c](https://github.com/openbsd/src/blob/master/sys/kern/uipc_syscalls.c#L155), parses the syscall arguments (standard for all syscalls), calls `pledge_socket`, and eventually calls `sobind` on the pointer to our socket, the mbuf carrying address information, and the metadata about the process that called this.

[`sobind`](https://github.com/openbsd/src/blob/1bf96e4c5a3205d8c238b1b17c9f5f96e325fb31/sys/kern/uipc_socket.c#L153) delegates out to the `pr_usrreq` function attached to the passed-in socket's protocol. Before we go directly to the appropriate `pr_usrreq` function, it's important we trace how that gets assigned in the first place. This will turn into quite the detour...

When we call [socreate](https://github.com/openbsd/src/blob/1bf96e4c5a3205d8c238b1b17c9f5f96e325fb31/sys/kern/uipc_socket.c#L104), which eventually gets called in [sys_socket](https://github.com/openbsd/src/blob/1bf96e4c5a3205d8c238b1b17c9f5f96e325fb31/sys/kern/uipc_syscalls.c#L71), we call one of two methods, [pffindproto](https://github.com/openbsd/src/blob/5271000b44abe23907b73bbb3aa38ddf4a0bce08/sys/kern/uipc_domain.c#L138) or [pffindtype](https://github.com/openbsd/src/blob/5271000b44abe23907b73bbb3aa38ddf4a0bce08/sys/kern/uipc_domain.c#L122). Both of these methods return a [protosw](https://github.com/openbsd/src/blob/5271000b44abe23907b73bbb3aa38ddf4a0bce08/sys/sys/protosw.h) pointer which includes the `pr_usrreq` function for whatever protocol gets returned. 

## TODO:  
- [ ] Link unlinked formatted functions to code.  
- [ ] Explain how `pr_usrreq` functions get linked to `protosw` instances.  
- [ ] Cover the interface to `pr_usrreq`.  
- [ ] Add details to descriptions.  
  - [ ] `socreate`  
  - [ ] `pffindproto`  
  - [ ] `pffindtype`  
- [ ] Consider reformatting this into an outline or Q&A format.
- [ ] Add an actual trace of function calls with sample arguments.
- [ ] Add code blocks for important structs or pieces of code.

## Questions (Some Stephen-specific)
1. What does `sw` in `protosw` stand for? _[Protocol switch table.](https://github.com/openbsd/src/blob/1917454e4749b1554c7401726ef01443c266afab/sys/sys/protosw.h#L36)_
2. What does it mean when a function starts with "/\*ARGSUSED\*/"? _[Obsolete hint for lint, looks like.](http://man.openbsd.org/style)_
3. Why is the only implementation of `bind` found in `uipc_syscalls.c`? What does "uipc" stand for? Is it "inter-process communication"?
4. What does the `...` mean at the end of a C function signature? _http://man.openbsd.org/OpenBSD-5.8/varargs.3_