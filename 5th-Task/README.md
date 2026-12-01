# 5th Task – Switch Security: VLANs, Port Security and Unused-Port Hardening (Cisco Packet Tracer)

## Objective
Build a single-subnet LAN and then **harden the access switch (S1)** against unauthorized devices:

1. Put the hosts in a named **VLAN 10 (Staff)** and give the switch a management IP.
2. Enable **port security** on three access ports, each with a different MAC-learning method and a different **violation mode** (`shutdown`, `restrict`, `protect`).
3. Prove the behaviour with pings, `show port-security` commands and the err-disable log messages.
4. Park all **unused ports** in a dead-end **VLAN 999 (Unused_Ports)** and shut them down.

## Topology

```
                     Router0 (PT8200, hostname R1)
                       Gi0/0/0 = 192.168.10.1
                              |
                         Fa0/1|
   PC0 ------Fa0/2----- Switch0 (2960-24TT, hostname S1) -----Fa0/4------ PC2
 192.168.10.11              Fa0/3                              192.168.10.13
                              |
                             PC1
                        192.168.10.12
```

| Device  | Role                              | Address            | Switch port |
|---------|-----------------------------------|--------------------|-------------|
| R1      | Default gateway                   | 192.168.10.1/24    | Fa0/1 (by elimination) |
| S1      | Access switch, management SVI     | 192.168.10.2/24 (VLAN 10) | – |
| PC0     | Static MAC security → `shutdown`  | 192.168.10.11/24   | Fa0/2 |
| PC1     | Sticky MAC, max 2 → `restrict`    | 192.168.10.12/24   | Fa0/3 |
| PC2     | Dynamic, max 1 → `protect`        | 192.168.10.13/24   | Fa0/4 |

> Port-to-PC mapping is taken from the MAC addresses in the `show port-security address` output (Step 10).

All screenshots are in [`images/`](images/), numbered in the order of the steps below.

---

## Step 1 – Configure the router (default gateway)
*Screenshot: `images/01-router-config.png`*

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitEthernet 0/0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# end
R1# write memory
```

- The PT8200 uses **three-part interface numbers** (`0/0/0`). The first attempt, `interface gigabitEthernet 0/0`, returned `%Invalid interface type and number`.
- The log line `Line protocol on Interface GigabitEthernet0/0/0, changed state to up` confirms the link is alive.
- `write memory` saves the config to NVRAM (`[OK]`).

![01-router-config](images/01-router-config.png)

## Step 2 – Configure the switch: VLAN 10, management SVI, access ports
*Screenshot: `images/02-switch-vlan-config.png`*

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# vlan 10
S1(config-vlan)# name Staff
S1(config-vlan)# exit
S1(config)# interface vlan 10
S1(config-if)# ip address 192.168.10.2 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# exit
S1(config)# ip default-gateway 192.168.10.1
S1(config)# interface range fastEthernet 0/1 - 4
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 10
S1(config-if-range)# exit
```

- `vlan10` (no space) was rejected with `% Invalid input detected at '^' marker.` – it must be `vlan 10`.
- The **SVI** (`interface vlan 10`) gives the switch an IP so it can be managed remotely; `ip default-gateway` lets it reach other subnets.
- `Interface Vlan10, changed state to up` appears once at least one access port in VLAN 10 is up.

![02-switch-vlan-config](images/02-switch-vlan-config.png)

## Step 3 – Give the PCs static IP addresses
*Screenshots: `images/03-pc0-static-ip.png`, `images/04-pc1-static-ip.png`*

On each PC: **Desktop → IP Configuration → Static**.

| PC  | IPv4 Address   | Mask          | Default Gateway |
|-----|----------------|---------------|-----------------|
| PC0 | 192.168.10.11  | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.12  | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.13  | 255.255.255.0 | 192.168.10.1 (see note in *Issues found*) |

The PC0 screenshot was taken while its gateway still read `192.168.1.1` (a typo). It was corrected to `192.168.10.1` – the later `ipconfig /all` output (Step 5) shows the corrected value.

![03-pc0-static-ip](images/03-pc0-static-ip.png)

![04-pc1-static-ip](images/04-pc1-static-ip.png)

## Step 4 – Verify connectivity to the gateway
*Screenshots: `images/05-pc0-ping-gateway.png`, `images/06-pc1-ping-gateway.png`*

`ping 192.168.10.1` from PC0 and PC1 → **4/4 replies, TTL=255** (TTL 255 = a router).

On PC1 the first attempt was `ping 192.168.1.1` (typo) and returned `Destination host unreachable` with 100 % loss – that address does not exist on this network. Retyping the correct gateway `192.168.10.1` succeeded.

![05-pc0-ping-gateway](images/05-pc0-ping-gateway.png)

![06-pc1-ping-gateway](images/06-pc1-ping-gateway.png)

## Step 5 – Record each PC's MAC address with `ipconfig /all`
*Screenshots: `images/07-pc0-ipconfig.png`, `images/08-pc1-ipconfig.png`, `images/09-pc2-ipconfig.png`*

The **Physical Address** of each PC is what port security will lock on to:

| PC  | MAC address (FastEthernet0) | IPv4 |
|-----|-----------------------------|------|
| PC0 | **0040.0B4B.3A3B** | 192.168.10.11 |
| PC1 | **0060.2F05.BA5B** | 192.168.10.12 |
| PC2 | **0060.70C0.7603** | 192.168.10.13 |

On PC2 the first command, `ip config /all`, returned `Invalid Command.` – the command is `ipconfig` (one word).

![07-pc0-ipconfig](images/07-pc0-ipconfig.png)

![08-pc1-ipconfig](images/08-pc1-ipconfig.png)

![09-pc2-ipconfig](images/09-pc2-ipconfig.png)

---

## Port security recap

| Violation mode | Drops offending traffic | Sends syslog / SNMP | Increments violation counter | Shuts the port (err-disable) |
|----------------|:---:|:---:|:---:|:---:|
| `protect`      | ✔ | ✘ | ✘ | ✘ |
| `restrict`     | ✔ | ✔ | ✔ | ✘ |
| `shutdown` (default) | ✔ | ✔ | ✔ | ✔ |

Port security only works on a port that is **statically `switchport mode access`** – which Step 2 already set.

## Step 6 – Fa0/2 (PC0): static secure MAC + `shutdown`
*Screenshot: `images/10-port-security-fa0-2.png`*

```
S1> enable
S1# configure terminal
S1(config)# interface fastEthernet 0/2
S1(config-if)# switchport port-security
S1(config-if)# switchport port-security maximum 1
S1(config-if)# switchport port-security mac-address 0040.0B4B.2A3B
S1(config-if)# switchport port-security violation shutdown
S1(config-if)# exit
```

- Several mistakes show up in the CLI window and are worth remembering: `configure terminal` fails in user mode (`enable` first), `maxmum` is a typo, and `mac-address violation shutdown` is wrong – **violation is its own keyword** (`port-security violation shutdown`).
- ⚠ The MAC that was typed, `0040.0B4B.2A3B`, differs by one character from PC0's real MAC `0040.0B4B.3A3B` (Step 5). Because of that, PC0 is treated as an **unauthorized device** – which is exactly what Step 9 demonstrates.

![10-port-security-fa0-2](images/10-port-security-fa0-2.png)

## Step 7 – Fa0/3 (PC1): sticky MAC, maximum 2, `restrict`
*Screenshot: `images/11-port-security-fa0-3.png`*

```
S1(config)# interface fastEthernet 0/3
S1(config-if)# switchport port-security
S1(config-if)# switchport port-security maximum 2
S1(config-if)# switchport port-security mac-address sticky
S1(config-if)# switchport port-security violation restrict
S1(config-if)# exit
```

- **Sticky** learning: the switch learns the MAC dynamically and then writes it into the running-config as a secure address (type `SecureSticky`).
- `maximum 2` allows two different devices (for example a PC plus an IP phone) on the port.
- `violation restriction` was rejected – the keyword is `restrict`.

![11-port-security-fa0-3](images/11-port-security-fa0-3.png)

## Step 8 – Fa0/4 (PC2): dynamic MAC, maximum 1, `protect`
*Screenshot: `images/12-port-security-fa0-4.png`*

```
S1(config)# interface fastEthernet 0/4
S1(config-if)# switchport port-security
S1(config-if)# switchport port-security maximum 1
S1(config-if)# switchport port-security violation protect
S1(config-if)# exit
```

With no `mac-address` command the port **learns the first MAC it sees** dynamically (not saved to the config) and then silently drops frames from any other source MAC.

![12-port-security-fa0-4](images/12-port-security-fa0-4.png)

---

## Step 9 – Test the result: PC0's port is shut down, PC1 and PC2 keep working
*Screenshots: `images/13-pc1-ping-after-security.png`, `images/14-pc2-ping-after-security.png`*

- In the topology, the **PC0 – Switch link turns red** (port down).
- PC1 and PC2 still reach the gateway: `ping 192.168.10.1` → 4/4 replies, 0 % loss.

![13-pc1-ping-after-security](images/13-pc1-ping-after-security.png)

![14-pc2-ping-after-security](images/14-pc2-ping-after-security.png)

## Step 10 – Read the violation log and the secure-MAC table
*Screenshot: `images/15-show-port-security-address.png`*

Log messages on the switch console when PC0 sent its first frame:

```
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/2, putting Fa0/2 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0040.0B4B.3A3B on port FastEthernet0/2.
%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to administratively down
```

```
S1# show port-security address
Vlan  Mac Address       Type              Ports
10    0040.0B4B.2A3B    SecureConfigured  Fa0/2
10    0060.2F05.BA5B    SecureSticky      Fa0/3
10    0060.70C0.7603    DynamicConfigured Fa0/4
```

| Port | Learned how | MAC | Matches PC |
|------|-------------|-----|-----------|
| Fa0/2 | Static (`SecureConfigured`) | 0040.0B4B.2A3B | ✘ (PC0 is …3A3B → violation) |
| Fa0/3 | Sticky (`SecureSticky`) | 0060.2F05.BA5B | ✔ PC1 |
| Fa0/4 | Dynamic | 0060.70C0.7603 | ✔ PC2 |

**To recover Fa0/2** after fixing the MAC (`no switchport port-security mac-address 0040.0B4B.2A3B`, then add the correct one): `shutdown` followed by `no shutdown` on the interface to clear err-disable.

![15-show-port-security-address](images/15-show-port-security-address.png)

## Step 11 – Secure-address aging and `show port-security interface`
*Screenshot: `images/16-port-security-aging-fa0-4.png`*

```
S1(config)# interface fastEthernet 0/4
S1(config-if)# switchport port-security aging time 30
S1(config-if)# do show port-security interface fastEthernet 0/4
```

Output highlights for Fa0/4:

| Field | Value |
|-------|-------|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Protect |
| Aging Time | 30 mins |
| Aging Type | Absolute |
| Maximum / Total MAC Addresses | 1 / 1 |
| Last Source Address:Vlan | 0060.70C0.7603:10 (PC2) |
| Security Violation Count | 0 |

- **Absolute** aging removes a learned MAC after the fixed time, no matter how active the device is; **inactivity** aging removes it only after the device has been silent for that time.
- Packet Tracer **rejected** `aging type inactive` and `aging type inactivity` (`% Invalid input detected`), so the type stayed at the default *Absolute*. On real IOS the keyword is `inactivity`.

![16-port-security-aging-fa0-4](images/16-port-security-aging-fa0-4.png)

---

## Step 12 – Create a "black-hole" VLAN for unused ports
*Screenshot: `images/17-vlan999-create.png`*

```
S1# configure terminal
S1(config)# vlan 999
S1(config-vlan)# name Unused_Ports
S1(config-vlan)# exit
```

Mistakes visible in the capture: `vlan 999` typed in **privileged EXEC** (must be in global config), a `switchpvlan` typo, and port-security aging commands entered in global config instead of interface mode. The log above them is the earlier Fa0/2 err-disable message.

![17-vlan999-create](images/17-vlan999-create.png)

## Step 13 – Assign unused ports 5–24 to VLAN 999 and shut them down
*Screenshot: `images/18-shutdown-unused-ports.png`*

```
S1(config)# interface range fastEthernet 0/5 - 24
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 999
S1(config-if-range)# shutdown
```

Each of `Fa0/5` … `Fa0/24` reports `changed state to administratively down`. Anyone plugging a device into a spare port gets no link, and even if the port were re-enabled it sits in a VLAN with no gateway and no other hosts.

![18-shutdown-unused-ports](images/18-shutdown-unused-ports.png)

## Step 14 – Final state of the topology
*Screenshot: `images/19-final-topology.png`*

- **PC0 link: red** – Fa0/2 is err-disabled by the `shutdown` violation.
- **PC1 and PC2 links: green** – their ports are secure-up.
- **Router and some switch ports: orange** – still converging at the moment of the capture (the file had just been reopened).

![19-final-topology](images/19-final-topology.png)

---

## Final switch configuration summary

```
hostname S1
!
vlan 10
 name Staff
vlan 999
 name Unused_Ports
!
interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1
!
interface range FastEthernet0/1 - 4
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address 0040.0B4B.2A3B
 switchport port-security violation shutdown
!
interface FastEthernet0/3
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
!
interface FastEthernet0/4
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation protect
 switchport port-security aging time 30
!
interface range FastEthernet0/5 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
```

> The screenshots show `write memory` only on the router. On the switch, finish with `copy running-config startup-config` so the settings survive a reload.

## Issues found while doing the lab

| # | Symptom | Cause | Fix |
|---|---------|-------|-----|
| 1 | `%Invalid interface type and number` | Router has 3-part interface IDs | `interface gigabitEthernet 0/0/0` |
| 2 | `vlan10` rejected | Missing space | `vlan 10` |
| 3 | PC0 gateway `192.168.1.1` | Typo | `192.168.10.1` |
| 4 | Ping to `192.168.1.1` → unreachable | Wrong address (not on this network) | Ping `192.168.10.1` |
| 5 | `configure terminal` rejected | User EXEC mode | `enable` first |
| 6 | `maxmum`, `restriction` rejected | Typos / wrong keyword | `maximum`, `restrict` |
| 7 | `mac-address violation shutdown` rejected | Wrong command structure | `port-security violation shutdown` |
| 8 | Fa0/2 goes err-disabled, PC0 link red | Secure MAC `…2A3B` ≠ PC0's `…3A3B` | Correct the MAC, then `shutdown` / `no shutdown` |
| 9 | `aging type inactivity` rejected | Not supported by Packet Tracer's 2960 | Keep default *Absolute* |
| 10 | `vlan 999` rejected | Entered in privileged EXEC | `configure terminal` first |
| 11 | PC2 `ipconfig` shows gateway **192.168.10.13** | Gateway field set to the PC's own IP | Should be `192.168.10.1` (traffic to the router still worked because the ping target is in the same subnet) |

## Key takeaways
1. A VLAN needs a name and member ports; the **SVI** gives the switch a management address inside it.
2. Port security has three ways to learn MACs – **static, sticky, dynamic** – and three **violation modes** – `protect`, `restrict`, `shutdown`.
3. `shutdown` is the most secure but needs manual recovery; `restrict` keeps the port up and logs; `protect` is silent.
4. Always **verify** with `show port-security address`, `show port-security interface`, and by watching the link colours and log messages.
5. Harden unused ports: **access mode + dead-end VLAN + shutdown**.

## Repo contents
```
5th-Task/
├── README.md
└── images/   (screenshots 01–19)
```
