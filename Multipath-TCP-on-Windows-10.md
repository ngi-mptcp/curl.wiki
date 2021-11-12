## What is this ?
This entry describes a demonstration of running Multipath TCP protocol (MPTCP, [RFC 8684](https://www.rfc-editor.org/rfc/rfc8684.html)) on Windows machine.  As you might know, Windows doesn't support MPTCP.  Generally, if an OS kernel doesn't support a protocol, using a virtual machine is a way to work around the issue, it restricts the usage model of applications.

Our approach is slightly different; use userspace network stack ported from Linux kernel, and linked it (as if using reusable library) in an application running on Windows.  Thus, Windows applications benefit new protocols in a ~native~ way.


## How is it even possible ?

Since MPTCP, more specifically TCP, is a complicated protocol which is not easily reimplemented in a weekend, we wished to use the most mature, and well-maintained implementations of MPTCP.   Linux Kernel Library ([LKL](https://github.com/lkl/linux)) is a perfect match on this use case.  LKL allows us to use Linux kernel code as a reusable library.  LKL has a syscall-like API for users so, we used this interface for Windows applications.

## Code: what is the diff from upstreamed LKL ?
Our implementations are available below.

- LKL (Linux Kernel Library): https://github.com/ngi-mptcp/lkl-next/releases/tag/milestone-3
The extension of this LKL fork is basically three extensions:
1. Fix several issues on MSYS2 build
1. Update base version of Linux kernel from 5.3 to 5.10 so that the upstreamed Linux kernel has MPTCP support
1. Implement network support as a virtio device on Windows with the Tap implementation (https://github.com/OpenVPN/tap-windows6/)

- curl + LKL: https://github.com/ngi-mptcp/curl/releases/tag/milestone-4
`curl` is used as an example of Windows application.  It basically requires modifications to use LKL instead of host kernel.

1. Replace POSIX socket API with LKL syscall API (e.g., `socket(2)` => `lkl_sys_socket()`)

## Demonstration
We use two machines, Windows as a HTTP client, Linux as a HTTP server, to demonstrate MPTCP communication.

#### Windows setup
- Install modified version of curl
We prepared a binary build of the curl executable, which is available from the release page (https://github.com/ngi-mptcp/curl/releases/tag/milestone-4).  You can simply download `curl.exe` from there.
- Install tap-windows from OpenVPN
I used a CLI installation so that we can reuse this under CI (github actions).
```
  curl -L -O https://swupdate.openvpn.org/community/releases/OpenVPN-2.5.3-I601-amd64.msi
  cmd.exe /c "start /wait msiexec /i OpenVPN-2.5.3-I601-amd64.msi ADDLOCAL=OpenVPN,Drivers.TAPWindows6,Drivers /qn /l*v c:\\msilog.txt"
```

- Configure windows tap
We have to configure a tap device as a member of bridge interface.

#### Linux setup
MPTCP in Linux kernel first appeared in version 5.6, so it basically required v5.6 or later kernel in the Linux machine.
And existing applications are not capable with MPTCP, we need to rewrite protocol number field of sockets (i.e., `IPPROTO_MPTCP`).  If we rewrite an application and rebuild it, we can use MPTCP, but we can dynamically write the value using `systemtap`.

- Install/setup systemtap
On Ubuntu 20.04, I cannot use the package version of `systemtap` due to mismatch of kernel version, so had to install systemtap (systemtap-4.5.tar.gz) from source.

- Once you successfully install systemtap, you can run a script.

I used the following command to do the job.
```
sudo stap -B CONFIG_MODVERSIONS=y -vg mptcp.stap
```

If this script is running, all applications using `SOCK_STREAM` use `IPPROTO_MPTCP` protocol, which is a switch to trigger MPTCP negotiation to other endpoints.

Here is a contents of script (same as https://github.com/multipath-tcp/mptcp_net-next/issues/18#issuecomment-650529642)

```
#! /usr/bin/env stap

%{
#include <linux/in.h>
#include <linux/ip.h>
%}

/* according to [1], RSI contains 'type' and RDX
 * contains 'protocol'.
 * [1] https://github.com/torvalds/linux/blob/master/arch/x86/entry/entry_64.S#L79
 */

function mptcpify () %{
    if (CONTEXT->kregs->si == SOCK_STREAM &&
        (CONTEXT->kregs->dx == IPPROTO_TCP ||
         CONTEXT->kregs->dx == 0)) {
                CONTEXT->kregs->dx = IPPROTO_MPTCP;
                STAP_RETVALUE = 1;
    } else {
         STAP_RETVALUE = 0;
    }
%}

probe kernel.function("__sys_socket") {
        if (mptcpify() == 1) {
                printf("command %16s mptcpified\n", execname());
        }
}
```

- disable TCP_CORK of nginx (`tcp_nopush off;`)

I'm gonna use `nginx` as a web server for this demonstration, but nginx failed to send a response if the above systemtap script is running.  I tentatively disabled TCP_CORK option for the nginx by changing `tcp_nopush` to off (default `on` in ubuntu 20.04).

---------------------------------------------

## Artifact

Voila !
Here is a screencast of the web hello world (Windows curl/Linux nginx) over MPTCP transport.


[![asciicast](https://asciinema.org/a/448605.svg)](https://asciinema.org/a/448605)

