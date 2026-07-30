# Windows Server 2022 & Windows 11 VM Setup (VMware Workstation 17)

Before I could build out the AD lab, I needed somewhere for it to live: a Server 2022 box to become the domain controller (DC01) and a Windows 11 box to sit as the client (CLIENT01). This is that part.

Heads up, no screenshots here. I built both VMs in the same sitting as the AD lab itself and didn't think to capture the install steps until I was already well into DCPromo.

## VMware over VirtualBox

Original plan was VirtualBox, but I already had Workstation 17 installed and honestly it's just a better tool for this. The virtual network editor makes isolated segments painless, snapshots don't flake on me, and it's closer to what you'd actually find running at an MSP anyway.

## Specs

Checked what the host could spare (Ryzen 9 9850X3D, plenty to go around) and landed here:

| VM | Role | vCPU | RAM | Disk |
|---|---|---|---|---|
| DC01 | Domain Controller | 2 | 4 GB | 60 GB thin-provisioned |
| CLIENT01 | Client | 2 | 4 GB | 60 GB thin-provisioned |

Both ISOs are Microsoft Evaluation Center builds, Server 2022 and Windows 11 Enterprise, 180-day eval licenses on each.

Installed both to the internal drive. I did check the external USB first out of curiosity and it capped out around 40MB/s despite the port rating, so that was a quick no. The NAS over the network wasn't seriously in the running either, an active VM disk is not something you want introducing network latency into the mix.

## Get the network right before touching an installer

This is the part that actually mattered. I wanted DC01 to be the DNS authority for its own isolated segment, not something sitting on my home network picking up a DHCP lease from my router.

In VMware's Virtual Network Editor: created `VMnet2`, host-only, DHCP switched off. Both VMs got their adapters pointed at it. No NAT, no bridge, no gateway. Just two machines that only know about each other.

## DC01

Went with Server 2022 Standard, Desktop Experience, not Server Core. I wanted the GUI for managing AD DS and DNS rather than doing every step through PowerShell. Standard install onto the 60GB disk, set the local admin password, renamed the box to `DC01`, then gave it a static IP on VMnet2: `192.168.50.10/24`. No gateway needed since there's nowhere else for this thing to go.

Left DNS and anything domain-related alone for now. That's the next lab's problem.

## CLIENT01

Straightforward Windows 11 install, local account since there's no domain yet to join. Renamed to `CLIENT01`, adapter on VMnet2, DHCP for the time being until the domain join step where its DNS gets pointed at DC01 directly.

## Where it lands

Two clean VMs sitting on their own private segment, ready for AD DS to go on DC01. That part's in the next writeup.
