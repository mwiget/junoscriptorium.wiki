[[/crpd/images/dell_s5212f_on.jpeg]]
Dell EMC PowerSwitch S5212F-ON

# cRPD on Dell S5212F-ON running OpenSwitch (OPX)

Somehow I managed to score this used half-width 1U, Broadcom Trident 3 based, Ethernet Switch with 3 100GbE and 12 25GbE ports. The initial idea was to run SONiC on it, after all, that version supports the ONIE bootloader and there are public references to SONiC for this particular device. Turns out, that's true, but it has not yet been upstreamed by Dell and only available as an Enterprise SONiC version, which I don't have access to. 

But then I found [OpenSwitch (OPX)](https://www.openswitch.net/), which does support this particular device, which was a breeze to install. 
OPX is based on Debian Linux and uses the [Switch Abstraction Interface (SAI)](https://github.com/opencomputeproject/SAI) to interface with the Broadcom Trident 3 Silicon. While OPX has instructions to add [Free Range Routing (FRR)](https://frrouting.org/), I'm more interested in turning this switch into a L2/L3 router with full Junos cRPD capabilities! 

### cRPD 20.3

OPX 3.2.1 runs on Debian Stretch and adding Docker wasn't hard at all, quickly followed by cRPD in host mode. CPU is ATM C3338 (2 cores) with 8GB of RAM.

```
admin@OPX:~$ cli show version
Hostname: OPX
Model: cRPD
Junos: 20.3R1.8
cRPD package version : 20.3R1.8 built by builder on 2020-09-21 08:26:07 UTC
```

```
admin@OPX:~$ docker exec crpd cli show interface routing | grep -a2 e101
Interface        State Addresses
e101-015-0       Down  ISO   enabled
e101-014-0       Up    ISO   enabled
                       INET  192.168.114.1
                       INET6 fe80::8e04:baff:fede:8ce
e101-013-0       Up    ISO   enabled
                       INET  192.168.113.1
                       INET6 fe80::8e04:baff:fede:8cd
e101-012-0       Down  ISO   enabled
e101-011-0       Down  ISO   enabled
e101-010-0       Down  ISO   enabled
e101-009-0       Down  ISO   enabled
e101-008-0       Down  ISO   enabled
e101-007-0       Down  ISO   enabled
e101-006-0       Down  ISO   enabled
e101-005-0       Down  ISO   enabled
e101-004-0       Down  ISO   enabled
e101-003-0       Up    ISO   enabled
                       INET  192.168.103.1
                       INET6 fe80::8e04:baff:fede:8c3
e101-002-0       Up    ISO   enabled
                       INET  192.168.102.1
                       INET6 fe80::8e04:baff:fede:8c2
e101-001-0       Up    ISO   enabled
                       INET  192.168.101.1
INET6 fe80::8e04:baff:fede:8c1
```

```
admin@OPX:~$ sudo opx-show-version
OS_NAME="OPX"
OS_VERSION="3.2.1"
PLATFORM="S5212F-ON"
ARCHITECTURE="x86_64"
INTERNAL_BUILD_ID="OpenSwitch blueprint for Dell 1.0.0"
BUILD_VERSION="3.2.1.0-rc4"
BUILD_DATE="2020-04-08T23:48:15-0700"
INSTALL_DATE="2020-12-22T11:16:29+00:00"
SYSTEM_UPTIME= 1 hour
SYSTEM_STATE= degraded
UPGRADED_PACKAGES=no
ALTERED_PACKAGES=yes
```

```
admin@OPX:~$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                2
On-line CPU(s) list:   0,1
Thread(s) per core:    1
Core(s) per socket:    2
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 95
Model name:            Intel(R) Atom(TM) CPU C3338 @ 1.50GHz
Stepping:              1
CPU MHz:               1499.985
BogoMIPS:              3000.00
Virtualization:        VT-x
L1d cache:             24K
L1i cache:             32K
L2 cache:              2048K
NUMA node0 CPU(s):     0,1
Flags:                 fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 sdbg cx16 xtpr pdcm sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave rdrand lahf_lm 3dnowprefetch epb ssbd ibrs ibpb stibp kaiser tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust smep erms mpx rdseed smap clflushopt intel_pt sha_ni xsaveopt xsavec xgetbv1 xsaves dtherm arat pln pts arch_capabilities
admin@OPX:~$ 
```

### cRPD 20.3

But to get to the desired state, the road was rather challenging (for me) and what comes next, are the various steps I had to take to finally get it all up and running with 20.4R1, kind of like an adventure game.

First, I simply stopped 20.3 and loaded the brand new crpd 20.4R1.12 on my switch. Instead of seeing my ISIS adjacencies being formed, I couldn't see any adjancencies, in fact, not even the ethernet ports anymore (apart from the mgmt eth0)! So I rebooted the device, and to my surprise, the interfaces were still gone !!! At this point I thought, hmm, maybe my 2nd hand, eBay scored switch failed just after a few days of running 24/7 .... So I re-installed OPX and ... lucky me, the switch was working again, but without cRPD. The reason a reboot didn't "fix" it, was my own doing of launching cRPD with the '--restart always' docker run option.

But why does cRPD 20.3 runs without problem, while 20.4 brings down and removes the revenue ports? To figure this out, I first started to look at differences. I couldn't look yet into the release notes, they weren't published at the time of digging into this. I did find out the following:
 20.4 doesn't use rpd-helper anymore to flush the routing table. That's done now when rpd starts. In addition, rpd-helper creates ' ip fou add port 6635 ipproto 137', but neither was the root cause I was chasing.
20.4 does create an irb virtual interface  of type vxlan. 20.3 didn't do that. 
I probably took the scenic route to figure out the existence of the irb interface: Launching crpd with or without NET_ADMIN rights and either in its own network namespace or default namespace and disabling rpd at launch, I realized, the issue must be a result of interactions via netlink(3). So I captured the messages using tcpdump via nlmon0 interface (found this hint at https://jvns.ca/blog/2017/09/03/debugging-netlink-requests/), first on crpd 20.3, then on 20.4 and started digging for differences. After some (extensive) grep, sort, uniq and diff's, I found out about the irb interface, which didn't exist in 20.3. 

Looing at this interface, I figured out its type vxlan with the following command, executed on another ubuntu server:

```
$ ip -details link show dev irb
12: irb: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/ether da:44:0e:24:b3:42 brd ff:ff:ff:ff:ff:ff promiscuity 0 minmtu 68 maxmtu 65535
vxlan external addrgenmode eui64 numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535
```

Ok, I'm getting somewhere ... if I try to create this irb interface of type vxlan on my switch, I ended up losing my revenue ports too!! 

So I looked into OPX on howto create a vxlan bridge interface and found this to work:

```
admin@OPX:~$ sudo opx-config-vxlan.py create bridge --name irbNamespace(command='create', name='irb', subcommand='bridge')
```

Now I was able to successfully launch cRPD 20.4 and get my adjacencies:

```
admin@OPX:~$ cli show isis adj
Interface             System         L State        Hold (secs) SNPA
e101-001-0            ubuntu1        2  Up                   19
```

```
admin@OPX:~$ cli show ver
Hostname: OPX
Model: cRPD
Junos: 20.4R1.12
cRPD package version : 20.4R1.12 built by builder on 2020-12-20 13:35:15 UTC
```

```
admin@OPX:~$ sudo opx-show-version
OS_NAME="OPX"
OS_VERSION="3.2.1"
PLATFORM="S5212F-ON"
ARCHITECTURE="x86_64"
INTERNAL_BUILD_ID="OpenSwitch blueprint for Dell 1.0.0"
```

As I'm not yet using vxlan on this switch, I tried also to just create a dummy irb interface prior to launching cRPD and that worked too. 

