# 1. Lab setup

## Wazuh server (VM 101)

### What I did
I built an Ubuntu Server 24.04 VM on my Proxmox server and installed Wazuh 5 in its
all-in-one configuration, with the manager, indexer and dashboard on one machine.

| Setting | Value |
| --- | --- |
| VM ID | 101 |
| OS | Ubuntu Server 24.04.5 LTS |
| CPU / RAM / Disk | 4 cores / 6 GB / 100 GB |
| NIC 1 (`ens18`) | `vmnat`, NAT network behind Proxmox, `10.20.0.100`, for the dashboard and updates |
| NIC 2 (`ens19`) | `vmbr1`, isolated lab network, `10.10.10.10/24` |
| SSH | Key only, key imported from GitHub during install |

The lab address is set with a netplan file ([config](../configs/wazuh-netplan-lab.yaml)).

| Wazuh part | Job |
| --- | --- |
| Agent | Runs on each victim, reads logs and sends them to the manager |
| Manager | Decodes logs, matches them against rules, raises alerts |
| Indexer | Stores and searches alerts |
| Dashboard | Web interface for investigating |

### Why
The two network cards keep the dashboard reachable from my laptop while the victims
send their logs over the isolated lab network, so attack traffic never touches my
home network. Wazuh's indexer is memory-hungry, so it gets 6 GB, the most I can give
it while leaving room for the rest of the lab.

### Result
<p align="center">
  <img src="../images/s02-wazuh-dashboard.jpg" width="700" alt="Wazuh dashboard"><br>
  <em>The Wazuh dashboard after installation, with no agents registered yet.</em>
</p>
<br>

<p align="center">
  <img src="../images/s02-vm-hardware.jpg" width="700" alt="VM hardware"><br>
  <em>VM 101 with one network card on the NAT network and one on the isolated lab bridge.</em>
</p>
<br>

<p align="center">
  <img src="../images/s02-ip-addresses.jpg" width="700" alt="IP addresses"><br>
  <em>ens18 on the NAT network at 10.20.0.100 and ens19 on the lab network at 10.10.10.10.</em>
</p>
<br>

### Problems and fixes
**The VM got no IP address during the Ubuntu install.** My server connects through a
Wi-Fi extender, which only passes traffic for the server's own hardware address, so
the router never saw the VM's DHCP requests. I created a NAT network in Proxmox for
the VMs instead. See
[my Proxmox lab networks doc](https://github.com/Fahid-A/proxmox-homelab/blob/main/docs/04-networking-and-vms.md#problem-2-vms-couldnt-get-an-ip-address-on-vmbr0) for how.