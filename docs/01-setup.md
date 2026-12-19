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
#### Problem 1: The VM got no IP address during the Ubuntu install
My server connects through a Wi-Fi extender, which only passes traffic for the server's own hardware address, so
the router never saw the VM's DHCP requests. I created a NAT network in Proxmox for
the VMs instead. See
[my Proxmox lab networks doc](https://github.com/Fahid-A/proxmox-homelab/blob/main/docs/04-networking-and-vms.md#problem-2-vms-couldnt-get-an-ip-address-on-vmbr0) for how.


## Ubuntu victim (VM 102)

### What I did
I built a small Ubuntu Server VM as the Linux target and installed the Wazuh agent on it.

| Setting | Value |
| --- | --- |
| VM ID | 102 |
| OS | Ubuntu Server 24.04.5 LTS |
| CPU / RAM / Disk | 1 core / 1 GB / 20 GB |
| Network | `vmbr1`, isolated lab network, `10.10.10.20/24`, no gateway |
| Wazuh agent | Enrolled with the manager's lab address, `10.10.10.10` |

I made it deliberately vulnerable:
- **A weak account**, `testuser` with the password `password123`. **Deliberately weak, lab only.**
- **Password SSH left on**, the opposite of how I hardened my Proxmox server.
- **Fake customer data** in `/srv/customer-data/accounts.txt`, for file integrity
  monitoring later.

### Why
Exposed SSH with a weak password is one of the most common real-world
misconfigurations, so it makes a realistic target for a brute-force attack. The
customer data stands in for something a bank would need to protect.

I installed the agent while the VM was on the NAT network so it could download the
package, and pointed it at the Wazuh server's lab address. I then moved the VM to the
isolated lab network and gave it a static address with no gateway, so it has no route
out. The agent enrolled automatically once both machines were on the same network.

The victim can't be reached from my home network. I manage it through the Proxmox
console, or by SSH via the Wazuh server, which sits on both networks and acts as a
jump host:

`ssh -J fahid@10.20.0.100 fahid_a@10.10.10.20`

### Result
<p align="center">
  <img src="../images/s03-agent-deploy.jpg" width="700" alt="Deploy new agent"><br>
  <em>Deploying the agent with the Wazuh server's lab address. The token was generated after this screenshot so it isn't shown.</em>
</p>
<br>

<p align="center">
  <img src="../images/s03-ssh-password.jpg" width="700" alt="Password SSH enabled"><br>
  <em>Password SSH deliberately left on for the brute-force test.</em>
</p>
<br>

<p align="center">
  <img src="../images/s03-vm-hardware.jpg" width="700" alt="VM 102 hardware"><br>
  <em>VM 102 on the isolated lab bridge with 1 core and 1 GB of RAM.</em>
</p>
<br>

<p align="center">
  <img src="../images/s03-lab-network.jpg" width="700" alt="Lab network"><br>
  <em>The victim at 10.10.10.20, reaching the Wazuh server over the lab network.</em>
</p>
<br>

<p align="center">
  <img src="../images/s03-agent-active.jpg" width="700" alt="Agent active"><br>
  <em>ubuntu-victim reporting to Wazuh.</em>
</p>
<br>

### Problems and fixes
#### Problem 1: The Ubuntu installer crashed
**What happened:** With 1 core and 1 GB of RAM, the installer froze and stopped
responding to the keyboard. It then ran all my queued key presses at once and failed
while configuring apt.

**Fix:** I gave the VM 2 cores and 2 GB for the install, then reduced it to 1 core and
1 GB once it was set up.

**Learned:** An installer can need more resources than the finished system.

#### Problem 2: Pasted commands failed with `[200~`
**What happened:** Commands pasted into SSH failed with errors like
`[200~sudo: command not found`.

**Cause:** Bracketed paste, a terminal feature that wraps pasted text in hidden
markers, which my terminal and the VM's shell weren't handling together.

**Fix:** `echo 'set enable-bracketed-paste off' >> ~/.inputrc`, then logging in again.
I'd hit the same problem on my Proxmox server.

#### Problem 3: No automatic IP address in the installer
**What happened:** As with the Wazuh server, the installer didn't show the address
Proxmox's DHCP had given it.

**Fix:** I set it manually to the address Proxmox had reserved for the VM in IPAM. See
[my Proxmox lab networks doc](https://github.com/Fahid-A/proxmox-homelab/blob/main/docs/04-networking-and-vms.md#problem-2-vms-couldnt-get-an-ip-address-on-vmbr0).