[[/crpd/images/dell_s5212f_on.jpeg]]
Dell EMC PowerSwitch S5212F-ON

# cRPD on Dell S5212F-ON running OpenSwitch (OPX)

Somehow I managed to score this used half-width 1U, Broadcom Trident 3 based, Ethernet Switch with 3 100GbE and 12 25GbE ports. The initial idea was to run SONiC on it, after all, that version supports the ONIE bootloader and there are public references to SONiC for this particular device. Turns out, that's true, but it has not yet been upstreamed by Dell and only available as an Enterprise SONiC version, which I don't have access to. 

But then I found [OpenSwitch (OPX)](https://www.openswitch.net/), which does support this particular device, which was a breeze to install. 
OPX is based on Debian Linux and uses the [Switch Abstraction Interface (SAI)](https://github.com/opencomputeproject/SAI) to interface with the Broadcom Trident 3 Silicon. While OPX has instructions to add [Free Range Routing (FRR)](https://frrouting.org/), I'm more interested in turning this switch into a L2/L3 router with full Junos cRPD capabilities! 




