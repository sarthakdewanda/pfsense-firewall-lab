# pfSense Firewall Lab

A virtualized home lab demonstrating core firewall engineering concepts using pfSense: network segmentation, interface configuration, DHCP, rule based traffic control, and attack mitigation. Built and tested end to end in VirtualBox with Kali Linux and Ubuntu Desktop as test hosts.

## Table of Contents

- [Overview](#overview)
- [Topology](#topology)
- [Tools Used](#tools-used)
- [Prerequisites](#prerequisites)
- [Lab Build](#lab-build)
  - [1. VM Creation](#1-vm-creation)
  - [2. pfSense Initial Setup](#2-pfsense-initial-setup)
  - [3. Reaching the pfSense WebGUI from the WAN](#3-reaching-the-pfsense-webgui-from-the-wan)
  - [4. LAN DHCP Configuration](#4-lan-dhcp-configuration)
  - [5. Firewall Rule: Allow Kali to Reach the Internal LAN](#5-firewall-rule-allow-kali-to-reach-the-internal-lan)
  - [6. Kali Linux Setup (Attacker)](#6-kali-linux-setup-attacker)
  - [7. Ubuntu Setup (Victim)](#7-ubuntu-setup-victim)
- [Traffic Control Demo](#traffic-control-demo)
  - [8. Generating Test Traffic (hping3)](#8-generating-test-traffic-hping3)
  - [9. Blocking Traffic and Verifying](#9-blocking-traffic-and-verifying)
- [Results Summary](#results-summary)
- [Key Takeaways](#key-takeaways)
- [Security Notes](#security-notes)
- [Reference](#reference)

## Overview

This project simulates a small edge firewall deployment. pfSense separates a WAN facing host (Kali) from an internal LAN host (Ubuntu), and firewall rules are used to control, and then explicitly block, traffic between the two zones.

**What this lab demonstrates:**
- Segmenting a network into WAN (external) and LAN (internal) zones using pfSense
- Assigning interfaces and configuring DHCP on an isolated LAN segment
- Writing and applying firewall rules to permit specific traffic between zones
- Simulating flood traffic with hping3 and observing it in Wireshark
- Writing a block rule to stop unwanted traffic and verifying the block through pfSense

## Topology

```
        Home Router (192.168.1.1/24)
                   |
            [ Bridged Adapter ]
                   |
        +----------+----------+
        |                     |
   pfSense WAN            Kali Linux
   (em0, 192.168.1.20/24)  (Attacker, Bridged, 192.168.1.19/24)
        |
   pfSense LAN
   (em1, 192.168.10.1/24)
        |
   [ Internal Network: LabNet ]
        |
   Ubuntu Desktop
   (Victim, Internal, 192.168.10.100/24)

   Admin PC (192.168.1.9/24), used to access the pfSense WebGUI over the WAN
```

| Device / Segment          | VirtualBox Adapter   | Interface | IP / Subnet             | Role                                |
|-----------------------------|-----------------------|-----------|----------------------------|----------------------------------------|
| Home LAN (physical)         | (host network)      | -         | 192.168.1.0/24              | Provides internet and bridges to the lab      |
| Admin PC                    | (physical host)     | -         | 192.168.1.9/24               | Used to access the pfSense WebGUI           |
| pfSense WAN                  | Bridged                | em0       | 192.168.1.20/24 (DHCP)      | Edge firewall toward the home LAN           |
| Kali Linux (Attacker)        | Bridged                | eth0      | 192.168.1.19/24              | External test host                      |
| Lab LAN (internal `LabNet`)  | Internal Network       | -         | 192.168.10.0/24              | Isolated subnet behind pfSense          |
| pfSense LAN                   | Internal `LabNet`      | em1       | 192.168.10.1/24              | Default gateway and DHCP server           |
| Ubuntu Desktop (Victim)       | Internal `LabNet`      | enp0s3    | 192.168.10.100/24            | Internal test host                      |

## Tools Used

- VirtualBox 7.x, hypervisor
- pfSense CE 2.8.1, firewall/router
- Kali Linux, external test host and traffic source
- Ubuntu Desktop 22.04, internal test host
- hping3, traffic generator
- Wireshark, packet capture and traffic analysis

## Prerequisites

- VirtualBox 7.x installed on the host
- ISO images: pfSense CE (latest amd64), Kali Linux (latest amd64), Ubuntu 22.04 Desktop (amd64)
- Minimum host resources: 8 GB RAM, 40 GB free disk
- Administrative rights on the host, needed to create bridged adapters

---

## Lab Build

### 1. VM Creation

**pfSense**
- OS Type: FreeBSD 64-bit, 2 vCPU, 2 GB RAM, 20 GB disk (dynamic)
- Adapter 1 was set to Bridged, attached to the physical NIC.

  ![pfSense Adapter 1](screenshots/01-pfsense-adapter1-bridged.png)

- Adapter 2 was set to Internal Network, named `LabNet`.

  ![pfSense Adapter 2](screenshots/02-pfsense-adapter2-internal.png)

**Kali Linux (Attacker)**
- OS Type: Debian 64-bit, 2 vCPU, 2 GB RAM, 15 GB disk
- Adapter 1 was set to Bridged.

  ![Kali Adapter 1](screenshots/03-kali-adapter1-bridged.png)

**Ubuntu Desktop (Victim)**
- OS Type: Ubuntu 64-bit, 2 vCPU, 2 GB RAM, 15 GB disk
- Adapter 1 was set to Internal Network, `LabNet`.

  ![Ubuntu Adapter 1](screenshots/04-ubuntu-adapter1-internal.png)

`LabNet` only needs to be created once. Typing the name into any VM's Network settings under Internal Network auto-creates it in VirtualBox.

After each OS install, the mounted ISO was detached and the VM was rebooted from its own virtual disk.

### 2. pfSense Initial Setup

pfSense was installed with the default options. From the console menu, the interfaces were assigned as follows: `em0` to WAN (Bridged), `em1` to LAN (LabNet).

WAN was left on DHCP and picked up `192.168.1.20/24` from the home router automatically. LAN was set to `192.168.10.1/24`.

  ![pfSense console interface assignment](screenshots/05-pfsense-console-interfaces.png)

### 3. Reaching the pfSense WebGUI from the WAN

By default, pfSense does not expose the WebGUI on the WAN interface, so a couple of steps are needed first.

From the console, option 8 (Shell) was selected, and the packet filter was temporarily disabled with:

```bash
pfctl -d
```

  ![pfSense shell, pfctl -d](screenshots/06-pfsense-shell-disable-filter.png)

With the filter down, the WebGUI was reached from the admin PC by browsing to the pfSense WAN IP. Default login is `admin` / `pfsense`.

  ![pfSense WebGUI dashboard](screenshots/07-pfsense-webgui-dashboard.png)

From the dashboard, a permanent rule was added so the GUI stays reachable without needing the filter disabled again:

1. Go to **Firewall > Rules > WAN**.
2. Click **Add** to create a new rule.
3. Set the fields as follows:

   | Field       | Value                          |
   |-------------|---------------------------------|
   | Action      | Pass                            |
   | Interface   | WAN                              |
   | Protocol    | TCP                              |
   | Source      | Network, 192.168.1.0/24         |
   | Destination | Address, 192.168.1.20 (pfSense WAN) |

  ![WAN GUI access rule form](screenshots/08-wan-rules-initial.png)

4. Click **Save**, then click **Apply Changes** at the top of the Rules page.

  ![WAN rules after saving](screenshots/09-wan-rule-saved.png)

WAN access to the WebGUI was confirmed working after this.

### 4. LAN DHCP Configuration

1. Go to **Services > DHCP Server > LAN**.
2. Tick **Enable DHCP server on LAN interface**.
3. Under Primary Address Pool, set the Address Pool Range. The lab used `192.168.10.100` to `192.168.10.199`.
4. Click **Save**.

  ![LAN DHCP server settings](screenshots/10-lan-dhcp-config.png)

### 5. Firewall Rule: Allow Kali to Reach the Internal LAN

To allow the external host to reach the internal host, a second rule was added on the WAN interface:

1. Go to **Firewall > Rules > WAN** and click **Add**.
2. Set the fields as follows:

   | Field       | Value                        |
   |-------------|--------------------------------|
   | Action      | Pass                           |
   | Interface   | WAN                             |
   | Protocol    | Any                             |
   | Source      | Address, 192.168.1.19 (Kali)   |
   | Destination | Address, 192.168.10.100 (Ubuntu) |

3. Click **Save**, then **Apply Changes**.

  ![WAN rule allowing Kali to Ubuntu](screenshots/11-wan-rule-allow-kali.png)

### 6. Kali Linux Setup (Attacker)

Kali picks up its IP automatically from the home router. This was confirmed with:

```bash
ifconfig
```

Since Kali sits on the WAN side and Ubuntu sits behind pfSense on a separate subnet, a static route was added so Kali knows how to reach the internal LAN through pfSense's WAN interface:

```bash
sudo ip route add 192.168.10.0/24 via 192.168.1.20
```

If the pfSense WAN IP ever changes after a DHCP renewal, this route needs to be updated to match.

### 7. Ubuntu Setup (Victim)

Ubuntu boots and receives `192.168.10.100` from the pfSense DHCP pool, with pfSense (`192.168.10.1`) set as both gateway and DNS.

This was verified with:

```bash
ifconfig
ping -c3 google.com
```

With addresses assigned on both ends and the WAN rule in place, connectivity was confirmed by pinging from Kali to Ubuntu. This succeeded.

---

## Traffic Control Demo

### 8. Generating Test Traffic (hping3)

On Ubuntu, Wireshark was installed and a capture was started to watch incoming traffic on the `enp0s3` interface:

```bash
sudo apt update && sudo apt install -y wireshark
sudo wireshark &
```

On Kali, a SYN flood was launched toward Ubuntu on port 80:

```bash
sudo hping3 --flood -S -p 80 192.168.10.100
```

  ![Kali running the hping3 SYN flood](screenshots/12-kali-hping3-flood.png)

Back on Ubuntu, Wireshark showed a large burst of inbound SYN packets from the Kali IP, confirming the traffic was reaching the host through pfSense.

  ![Wireshark showing the flood in progress](screenshots/13-wireshark-flood-active.png)

### 9. Blocking Traffic and Verifying

A new firewall rule was added to block the Kali host:

1. Go to **Firewall > Rules > WAN** and click **Add**.
2. Set the fields as follows:

   | Field       | Value                        |
   |-------------|--------------------------------|
   | Action      | Block                          |
   | Interface   | WAN                             |
   | Source      | Address, 192.168.1.19 (Kali)   |
   | Destination | Address, 192.168.10.100 (Ubuntu) |
   | Log         | Enabled                         |

3. Click **Save**, then **Apply Changes**.

  ![Final WAN rule set with the block rule added](screenshots/14-wan-rule-block.png)

After applying, Wireshark on Ubuntu was filtered to `ip.addr==192.168.1.19` and showed zero packets, confirming the flood had stopped.

  ![Wireshark filtered, no packets from Kali](screenshots/15-wireshark-flood-blocked.png)

The block was also confirmed directly on pfSense. Hovering over the state counter for the block rule under **Firewall > Rules > WAN** showed the rule had matched and dropped a large volume of traffic from Kali (over 3.2 million packets, 123 MB), which lines up with the flood that was generated.

  ![pfSense state details showing dropped packets](screenshots/16-pfsense-block-proof.png)

---

## Results Summary

| Stage                     | Outcome                                                  |
|----------------------------|-----------------------------------------------------------|
| Pre-mitigation              | SYN flood from Kali reached Ubuntu, visible as a packet burst in Wireshark |
| Post-mitigation             | Flood traffic blocked at the pfSense WAN rule, confirmed in Wireshark and in pfSense's own state table |

This confirms pfSense correctly enforced network segmentation and firewall policy, stopping unwanted traffic between zones in real time.

## Key Takeaways

- Built a two zone pfSense lab (WAN/LAN) with DHCP handled automatically on the WAN side and a manually configured DHCP scope on the LAN side.
- Practiced VirtualBox networking modes, Bridged versus Internal Network, along with static routing between isolated segments.
- Wrote and tested firewall rules end to end: allow rule, traffic generation, block rule, and verification.

## Security Notes

- This lab is fully isolated from any production network and should stay that way. Internal traffic never touches systems outside the LabNet segment.
- All hosts (Ubuntu, Kali, pfSense) should be kept up to date to patch known vulnerabilities before any further use.

## Reference

- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
- [pfSense Firewall Rules Documentation](https://docs.netgate.com/pfsense/en/latest/firewall/index.html)
