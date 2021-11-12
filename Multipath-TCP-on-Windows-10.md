- What is this
- Why do we need this
- Code
  - LKL (Linux Kernel Library): https://github.com/ngi-mptcp/lkl-next/releases/tag/milestone-3
  - curl + LKL: https://github.com/ngi-mptcp/curl/releases/tag/milestone-4
- Demonstration
  - (Windows) Install LKL-embeded curl
  - (Windows) configure windows tap
  - (Linux) Install/setup systemtap
    - On Ubuntu 20.04, I cannot use the package version of `systemtap` due to mismatch of kernel version, so had to install systemtap (systemtap-4.5.tar.gz) from source.
    - run script (https://github.com/multipath-tcp/mptcp_net-next/issues/18#issuecomment-650529642)
      - `sudo stap -B CONFIG_MODVERSIONS=y -vg mptcp.stap`
    - disable TCP_CORK of nginx (`tcp_nopush off;`)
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


[![asciicast](https://asciinema.org/a/448605.svg)](https://asciinema.org/a/448605)

