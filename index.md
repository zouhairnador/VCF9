---
layout: default
title: "VCF 9.1.1 Transit Gateway: three scenarios"
description: "How a VM reaches the physical network: preparation, configuration in vCenter, tests and routing path."
---

# VCF 9.1.1 Transit Gateway: three scenarios
{:.no_toc}

How a VM reaches the physical network: preparation, configuration in
vCenter, tests and routing path. 23 December 2026.
{:.lead}

<details class="toc" markdown="1">
<summary>Contents</summary>

* TOC
{:toc}

</details>

## Introduction

I started learning VCF 9 after Broadcom's changes between VCF 5 and VCF 9. As an Vmware/NSX architect, I quickly recognised the concepts I already knew. Many of them are familiar NSX components, renamed or presented in a different way.

What really changes is where we work. Most of the tasks we used to do in the NSX UI can now be done from vCenter, in the vSphere Client, or from VCF Automation, which I will cover in another post.

A good example is the Transit Gateway: a logical router that lives inside NSX, but that we create from the vCenter UI.

There are several ways to deploy it, and the right one depends on what you need. In this post, I present three scenarios, each with its own use case:

1. **Centralized:** the traffic leaves through NSX Edge nodes and a Tier-0 gateway.
2. **Distributed:** each ESXi host sends the traffic directly to a VLAN, with no NSX Edge.
3. **Distributed with a VNA:** the VMs stay on a private subnet, and a Virtual Network Appliance does the NAT, still with no NSX Edge.

## The lab

The tests run in a **Holodeck** lab: a complete VCF 9.1.1 platform in
which even the ESXi hosts are virtual machines. It has two domains. The
**management domain** runs the tools that drive the platform. The
**workload domain wld01** runs the applications: this is where all the
tests are done, on its hosts, its NSX and the port groups of its
distributed switch.

The **HoloRouter** is a VM too. It simulates what a real data centre has
above the servers: a Top-of-Rack switch or a physical router. One small
VM, **test-alpine**, is used for every test. The question is always the
same: how does test-alpine leave its ESXi host and reach the HoloRouter?
Only the path between the two changes.

<a class="shot" href="images/image52.png"><img src="images/image52.png" alt="Holodeck lab: HoloRouter, VLAN trunk, management domain, workload domain wld01 with test-alpine" style="width:73%" loading="lazy"></a>

### The words to know

| **Word**                  | **In simple words**                                                           | **In NSX words**                                               |
|---------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------|
| **ESXi**                  | The server that runs the VMs (itself a VM in this lab)                        | Host transport node                                            |
| **VLAN**                  | A network of the physical world, known by the HoloRouter                      | External VLAN                                                  |
| **Segment**               | A virtual switch. The VMs on it talk directly to each other                   | Overlay segment, identified by a VNI                           |
| **VPC**                   | A private network area with its own gateway                                   | Its gateway is of type Tier-1                                  |
| **Transit Gateway (TGW)** | The router that links the VPCs together and to the outside                    | Of type Tier-0 (a VRF of the Tier-0 in the CLI for scenario 1) |
| **DR**                    | The routing part, present inside the ESXi hosts                               | Distributed Router                                             |
| **SR**                    | The service part (NAT, link to the physical network), present on an appliance | Service Router                                                 |
| **Edge**                  | The appliance VM that carries the SR in scenario 1                            | NSX Edge node                                                  |
| **VNA**                   | A small appliance VM that does the NAT in scenario 3                          | Virtual Network Appliance                                      |
| **NAT**                   | Replaces one address with another when the packet leaves                      | SNAT (many to one), External IP (1:1)                          |
| **Next hop**              | The next router on the path                                                   | Gateway column of the forwarding table                         |
| **External IP block**     | The reserve of addresses that may be seen outside the VPCs                    | IP block, visibility External                                  |

### The three scenarios

| **Scenario**                | **Path to the outside**                                       | **What it needs**              | **Address seen outside**              |
|-----------------------------|---------------------------------------------------------------|--------------------------------|---------------------------------------|
| **1. Centralized**          | ESXi host, then NSX Edge (TGW and Tier-0), then VLAN 19 or 20 | Edge cluster, Tier-0, BGP      | The address of the VM                 |
| **2. Distributed**          | ESXi host, then VLAN 22                                       | One VLAN and its subnet        | The address of the VM                 |
| **3. Distributed with VNA** | ESXi host, VNA for the NAT, then VLAN 23                      | One VLAN, its subnet and a VNA | One address shared by the private VMs |

The address seen outside depends on the **type of subnet**, not on the
type of Transit Gateway. Scenarios 1 and 2 use a public subnet (no NAT).
Scenario 3 uses a private subnet (NAT). A private subnet behind a
centralized Transit Gateway would also need NAT, done on the Edge nodes.

## Preparation

Everything below must be ready before opening the Transit Gateway
wizard.

<a class="shot" href="images/image53.png"><img src="images/image53.png" alt="Build order: VLANs, NSX appliance, IP blocks, External Connection, Transit Gateway, VPC, subnet, VM" style="width:100%" loading="lazy"></a>

### VLANs

The HoloRouter owns the gateway of each VLAN. The ESXi hosts of the
workload domain must receive VLAN 22 and 23.

| **VLAN** | **Subnet**    | **HoloRouter address** | **Used by** | **Role**                         |
|----------|---------------|------------------------|-------------|----------------------------------|
| **19**   | 10.1.6.0/25   | 10.1.6.1               | Scenario 1  | First uplink of the Tier-0, BGP  |
| **20**   | 10.1.6.128/25 | 10.1.6.129             | Scenario 1  | Second uplink of the Tier-0, BGP |
| **22**   | 10.1.7.128/25 | 10.1.7.129             | Scenario 2  | Direct exit of the hosts         |
| **23**   | 10.1.8.0/25   | 10.1.8.1               | Scenario 3  | Direct exit of the hosts         |

> **For VLAN 22 and 23, Broadcom asks for three things.** The VLAN
> reaches every ESXi host, on the same physical cards as the NSX overlay
> (TEP). The gateway accepts to send a packet back on the VLAN it came
> from, and has ICMP redirects disabled: on a firewall, check that this
> is allowed. No server is placed on this VLAN, because its traffic
> could become asymmetric.

### External IP blocks

Virtual Private Clouds \> Configure \> IP Blocks \> Add IP Address
Block. Same form for the three blocks; the capture shows the one of
scenario 3.

<a class="shot" href="images/image54.jpg"><img src="images/image54.jpg" alt="Add IP Address Block form for ext-block-vna" style="width:100%" loading="lazy"></a>

> **Visibility External** means that the addresses may be used and seen
> outside the VPCs. It does not mean Internet.

| **Block**          | **Range**     | **Scenario** | **Rule to respect**                                                                                    |
|--------------------|---------------|--------------|--------------------------------------------------------------------------------------------------------|
| **ext-block-ctgw** | 10.150.0.0/23 | 1            | A free range that exists on **no VLAN**. The physical network learns it by BGP.                        |
| **ext-block-dtgw** | 10.1.7.192/26 | 2            | A **part of the VLAN 22 subnet** (10.1.7.128/25). The physical network finds these addresses with ARP. |
| **ext-block-vna**  | 10.1.8.64/26  | 3            | A **part of the VLAN 23 subnet** (10.1.8.0/25). Same reason.                                           |

For scenarios 2 and 3, NSX accepts a block outside the VLAN subnet
without an error, but the answers never come back. Also exclude from the
block every address already used on the VLAN. Two Transit Gateways must
not share the same external addresses.

### Scenario 1 only: Edge cluster, Tier-0 and BGP

The Edge cluster edgecl-wld-a (edge-wld01-01a and edge-wld01-02a) and
the Tier-0 t0-wld-a already exist. The Tier-0 has one uplink on VLAN 19,
one on VLAN 20, and a BGP session with the HoloRouter on each. One
option remains to tick: NSX \> Networking \> Tier-0 Gateways \> t0-wld-a
\> Edit \> Route Re-distribution.

<a class="shot" href="images/image55.jpg"><img src="images/image55.jpg" alt="Tier-0 route redistribution with Transit Gateway Static ticked" style="width:100%" loading="lazy"></a>

> **Transit Gateway Static** decides whether the Tier-0, on the Edge
> nodes, announces the VPC networks to the physical router (here the
> HoloRouter VM). Ticked: the HoloRouter learns 10.150.0.0/26 by BGP and
> knows how to answer. Not ticked: the VM can send, but the HoloRouter
> has no route back, so the ping fails. See Broadcom KB 436988.

### Scenario 3 only: VNA cluster

NSX \> System \> Fabric \> VNA Clusters \> Add Cluster. Give the cluster
name, the form factor, then add the node: name, resource pool, datastore
and management address.

| **Cluster**     | **Node**      | **Management address** | **Role**                    |
|-----------------|---------------|------------------------|-----------------------------|
| **vnacl-wld01** | vna-wld01-01a | 10.1.1.194             | NAT for the private subnets |

> One node is enough for a lab. **Broadcom recommends two nodes** for
> high availability: with a single one, the private VMs lose the outside
> if it stops.

### Scenario 3 only: External Connection

vCenter \> Configure \> Networking \> External Connection \> Add
External Connection. In scenarios 1 and 2 the same object is created
inside the wizard.

<a class="shot" href="images/image56.jpg"><img src="images/image56.jpg" alt="Add External Connection form, VLAN 23" style="width:78%" loading="lazy"></a>

> **One Transit Gateway per host on a connection.** The form says it: on
> a given ESXi host, only one Transit Gateway can attach to this
> connection. VLAN 22 is already taken by scenario 2 on the same hosts,
> so scenario 3 has its own VLAN, 23. **Gateway CIDR** is the address of
> the physical router with the mask of the VLAN, not an address for NSX.

### Segments

You create the segment of the VM (a VPC subnet). NSX creates by itself
the transit segments between the routers.

<a class="shot" href="images/image57.png"><img src="images/image57.png" alt="Segments of each scenario and the two neighbours each one connects" style="width:100%" loading="lazy"></a>

### How to read the two connectivity choices

Two different menus offer the value **None**. They do not mean the same
thing.

#### Connection, in the Transit Gateway wizard

| **Choice**                      | **What it does**                                                        | **When to choose it**                                                               |
|---------------------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **None**                        | The VPCs of this Transit Gateway talk to each other, but nothing leaves | An isolated environment. Wrong choice for the tests here: no path to the HoloRouter |
| **Centralized Connection**      | Exit through a Tier-0 on Edge nodes, with BGP                           | Scenario 1                                                                          |
| **Distributed VLAN Connection** | Exit directly from each ESXi host on a VLAN                             | Scenarios 2 and 3                                                                   |

#### Connectivity Policy, in the VPC form

It only filters the traffic **between VPCs of the same Transit
Gateway**. It never blocks or opens the path to the outside, and it
never gives access to a private subnet.

| **Choice**      | **Who this VPC can reach**                                    | **When to choose it**                                 |
|-----------------|---------------------------------------------------------------|-------------------------------------------------------|
| **None**        | All the other VPCs without a policy, and the Promiscuous ones | One tenant, or a lab with one VPC per Transit Gateway |
| **Isolated**    | Only the Promiscuous VPCs                                     | Tenants that must never see each other                |
| **Community**   | The VPCs of its own group, and the Promiscuous ones           | Several VPCs of the same customer or project          |
| **Promiscuous** | All the VPCs                                                  | Shared services: DNS, backup, monitoring              |

> **None is correct in this lab** because each Transit Gateway carries a
> single VPC: there is nobody to filter. **It is the wrong choice when
> several tenants share one Transit Gateway**: their public subnets, and
> their Private - Transit Gateway subnets, can reach each other. Use
> Isolated or Community, or one Transit Gateway per tenant. According to
> the Broadcom blog, the policies require the Advanced Cyber Compliance
> add-on.

## Scenario 1: Centralized

<a class="shot" href="images/image58.png"><img src="images/image58.png" alt="Scenario 1, path of the packet from test-alpine to the HoloRouter" style="width:100%" loading="lazy"></a>

### Technical diagram

Left: the logical view, as in the VMware documentation. Right: where
each router really runs in the lab.

<a class="shot" href="images/image59.png"><img src="images/image59.png" alt="Scenario 1, logical and physical view" style="width:100%" loading="lazy"></a>

### Values used

| **Object**              | **Name**        | **Value**                                 |
|-------------------------|-----------------|-------------------------------------------|
| **Transit Gateway**     | tgw-centralized | Centralized Connection                    |
| **External Connection** | ext-ctgw-t0     | Tier-0 t0-wld-a                           |
| **External IP block**   | ext-block-ctgw  | 10.150.0.0/23                             |
| **VPC**                 | vpc-a           | private block 172.16.10.0/24              |
| **Subnet**              | vpc-a-public    | Public, 10.150.0.0/26, gateway 10.150.0.1 |
| **VM**                  | test-alpine     | 10.150.0.20/26                            |

### Build it in vCenter

#### Create the Transit Gateway

Networking \> Virtual Private Clouds \> Actions \> New Transit Gateway.

<a class="shot" href="images/image60.jpg"><img src="images/image60.jpg" alt="New Transit Gateway, Centralized Connection" style="width:100%" loading="lazy"></a>

#### Link it to the Tier-0

Keep Create New and fill in the External Connection.

<a class="shot" href="images/image61.jpg"><img src="images/image61.jpg" alt="External Connection to t0-wld-a" style="width:100%" loading="lazy"></a>

#### Choose the external IP block

Add ext-block-ctgw, then Save.

<a class="shot" href="images/image62.jpg"><img src="images/image62.jpg" alt="External IP block ext-block-ctgw" style="width:100%" loading="lazy"></a>

> The text under the field asks for a block inside the Gateway CIDR.
> This rule is for a VLAN connection (scenarios 2 and 3): a centralized
> connection has no Gateway CIDR, and BGP announces the block. When you
> click Save, the wizard also creates a **VPC Connectivity Profile**: it
> groups the Transit Gateway, the blocks and the NAT choice.

#### Create the VPC

Virtual Private Clouds \> Actions \> New VPC. Name: vpc-a. Open Advanced
Settings.

<a class="shot" href="images/image63.jpg"><img src="images/image63.jpg" alt="New VPC vpc-a" style="width:100%" loading="lazy"></a>

> **Connectivity Profile** attaches the VPC to its Transit Gateway: with
> the wrong profile, the VPC leaves by another exit. **Connectivity
> Policy** stays on None because vpc-a is alone on this Transit Gateway
> (see the Preparation chapter).

#### Create the public subnet

vpc-a \> Actions \> New Subnet. Check the summary, then Finish.

<a class="shot" href="images/image64.jpg"><img src="images/image64.jpg" alt="Summary of subnet vpc-a-public" style="width:100%" loading="lazy"></a>

> **Public** does not connect the VM to the Internet. The segment joins
> the VM to the VPC gateway, inside the host. From there the packet is
> routed to the Edge nodes. Public only means that 10.150.0.0/26 is
> routed outside the VPC with no NAT.

#### Connect test-alpine to vpc-a-public

Hosts and Clusters \> right-click test-alpine \> Edit Settings \>
Network adapter 1 \> Browse. Select the segment, click OK, then OK
again.

<a class="shot" href="images/image65.jpg"><img src="images/image65.jpg" alt="Selecting vpc-a-public as the network of the VM" style="width:100%" loading="lazy"></a>

#### Give the VM its address

In the console of test-alpine:

```text
ip addr flush dev eth0
ip addr add 10.150.0.20/26 dev eth0
ip route add default via 10.150.0.1
```

The gateway is the VPC gateway, never the HoloRouter. These commands are
lost when the VM restarts.

### Test it

```text
ping -c 2 10.150.0.1
ping -c 4 10.1.7.129
traceroute -n -m 8 10.1.7.129
```

<a class="shot" href="images/image66.png"><img src="images/image66.png" alt="Ping results of scenario 1" style="width:82%" loading="lazy"></a>

<a class="shot" href="images/image67.png"><img src="images/image67.png" alt="Traceroute of scenario 1, 4 hops" style="width:82%" loading="lazy"></a>

> The hop 3 shows two addresses because the packets are shared between
> the Tier-0 of the two Edge nodes. The VM console captures were blurry
> and have been retyped: addresses, ttl and results are certain, but a
> digit in some response times may differ.

### Follow the routes

On each router, the longest matching route gives the next hop.

<a class="shot" href="images/image68.png"><img src="images/image68.png" alt="Scenario 1, routing path outbound and return" style="width:100%" loading="lazy"></a>

### See it inside the ESXi host and the Edge

On the ESXi host of the workload domain that runs the test VM, the
forwarding table of the Transit Gateway DR shows where the packet goes
next.

```text
nsxcli
get gateways
get gateway <UUID of the TGW DR> forwarding
```

<a class="shot" href="images/image69.jpg"><img src="images/image69.jpg" alt="Forwarding table of the DR of tgw-centralized" style="width:82%" loading="lazy"></a>

> Everything unknown goes to 169.254.0.2, the SR of the Transit Gateway
> on the active Edge node. The packet travels in a Geneve tunnel between
> the host and the Edge. A single next hop indicates an active/standby
> Transit Gateway.

On an Edge node, get gateways lists the routers with their role.

<a class="shot" href="images/image70.jpg"><img src="images/image70.jpg" alt="Routers present on an Edge node" style="width:82%" loading="lazy"></a>

The Tier-0 knows the way back to the VPC.

<a class="shot" href="images/image71.jpg"><img src="images/image71.jpg" alt="Tier-0 route to 10.150.0.0/26" style="width:82%" loading="lazy"></a>

> **tgws** = Transit Gateway Static. This is the route that the option
> of the Preparation chapter announces to the HoloRouter. The two **b**
> lines are routes learnt by BGP, one per uplink.

## Scenario 2: Distributed

<a class="shot" href="images/image72.png"><img src="images/image72.png" alt="Scenario 2, path of the packet" style="width:100%" loading="lazy"></a>

### Technical diagram

Left: the logical view, as in the VMware documentation. Right: where
each router really runs in the lab.

<a class="shot" href="images/image73.png"><img src="images/image73.png" alt="Scenario 2, logical and physical view" style="width:100%" loading="lazy"></a>

### Values used

| **Object**              | **Name**        | **Value**                                 |
|-------------------------|-----------------|-------------------------------------------|
| **Transit Gateway**     | tgw-distributed | Distributed VLAN Connection               |
| **External Connection** | ext-dtgw-vlan22 | VLAN 22, gateway 10.1.7.129/25            |
| **External IP block**   | ext-block-dtgw  | 10.1.7.192/26 (inside the VLAN subnet)    |
| **VPC**                 | vpc-b           | private block 172.16.20.0/24              |
| **Subnet**              | vpc-b-public    | Public, 10.1.7.192/27, gateway 10.1.7.193 |
| **VM**                  | test-alpine     | 10.1.7.201/27                             |

### Build it in vCenter

#### Create the Transit Gateway

Networking \> Virtual Private Clouds \> Actions \> New Transit Gateway.

<a class="shot" href="images/image74.jpg"><img src="images/image74.jpg" alt="New Transit Gateway, Distributed VLAN Connection" style="width:100%" loading="lazy"></a>

#### Describe the VLAN

The External Connection is created here, inside the wizard.

<a class="shot" href="images/image75.jpg"><img src="images/image75.jpg" alt="External Connection on VLAN 22" style="width:100%" loading="lazy"></a>

> **Gateway CIDR** is the HoloRouter, 10.1.7.129. With its /25 mask it
> tells NSX the limits of the VLAN subnet. The **external IP block**
> must stay inside these limits: the HoloRouter then sees the VMs as
> neighbours on VLAN 22, and needs neither a route nor BGP.

#### Leave the VNA empty

Click Save.

<a class="shot" href="images/image76.jpg"><img src="images/image76.jpg" alt="VPC Services page, no VNA, NAT off" style="width:100%" loading="lazy"></a>

> A public subnet needs no NAT, so no VNA. The consequence: a VM on a
> **private** subnet of this Transit Gateway cannot go out, unless it
> receives an External IP (see the option at the end of this chapter).

#### Create the VPC

Virtual Private Clouds \> Actions \> New VPC. Name: vpc-b.

<a class="shot" href="images/image77.jpg"><img src="images/image77.jpg" alt="New VPC vpc-b" style="width:100%" loading="lazy"></a>

#### Create the public subnet

vpc-b \> Actions \> New Subnet.

<a class="shot" href="images/image78.jpg"><img src="images/image78.jpg" alt="Summary of subnet vpc-b-public" style="width:100%" loading="lazy"></a>

> **VPC Gateway Connectivity** set to No would cut the segment from its
> gateway: the VMs would only talk to each other. The subnet takes
> 10.1.7.192 to .223; the rest of the block (.224 to .255) stays free
> for External IPs.

#### Connect test-alpine to vpc-b-public

Hosts and Clusters \> right-click test-alpine \> Edit Settings \>
Network adapter 1 \> Browse. Select the segment, click OK, then OK
again.

<a class="shot" href="images/image79.jpg"><img src="images/image79.jpg" alt="Selecting vpc-b-public as the network of the VM" style="width:100%" loading="lazy"></a>

#### Give the VM its address

In the console of test-alpine:

```text
ip addr flush dev eth0
ip addr add 10.1.7.201/27 dev eth0
ip route add default via 10.1.7.193
```

The gateway is the VPC gateway, never the HoloRouter. These commands are
lost when the VM restarts.

### Test it

The HoloRouter answers on 10.1.7.129 (VLAN 22) and on 10.1.8.1 (VLAN
23): it is the same router.

```text
ping -c 3 10.1.7.129
traceroute -n -m 5 10.1.8.1
```

<a class="shot" href="images/image80.png"><img src="images/image80.png" alt="Ping results of scenario 2" style="width:100%" loading="lazy"></a>

<a class="shot" href="images/image81.png"><img src="images/image81.png" alt="Traceroute of scenario 2, 3 hops" style="width:100%" loading="lazy"></a>

### Follow the routes

No Edge and no BGP: the host routes the packet and puts it on the VLAN
itself.

<a class="shot" href="images/image82.png"><img src="images/image82.png" alt="Scenario 2, routing path outbound and return" style="width:100%" loading="lazy"></a>

> **Why the answer has ttl=64.** The HoloRouter asks on the VLAN who
> owns 10.1.7.201. The Transit Gateway of the host that runs the VM
> answers with the MAC address of the VM. The frame is then delivered to
> the VM without crossing a router. If the VM moves to another host,
> that host answers instead.

### See it inside the ESXi host

The Transit Gateway is distributed: Broadcom describes it as present on
every ESXi host. We look at the host of the workload domain that runs
the test VM.

```text
get gateways
```

<a class="shot" href="images/image83.jpg"><img src="images/image83.jpg" alt="Routers present on the ESXi host" style="width:100%" loading="lazy"></a>

The segments known by the host:

```text
get segments
```

<a class="shot" href="images/image84.jpg"><img src="images/image84.jpg" alt="Segments present on the ESXi host" style="width:100%" loading="lazy"></a>

The exit is on the host itself:

```text
get gateway <UUID of the TGW DR> interfaces
```

<a class="shot" href="images/image85.jpg"><img src="images/image85.jpg" alt="VLAN uplink interface of the Transit Gateway" style="width:100%" loading="lazy"></a>

> **unnumbered**: the Transit Gateway uses no address of its own on VLAN
> 22. This saves one address per host.

Its forwarding table shows the exit and the route to the VPC:

<a class="shot" href="images/image86.jpg"><img src="images/image86.jpg" alt="Forwarding table of the DR of tgw-distributed" style="width:100%" loading="lazy"></a>

### Option: a private VM with an External IP

Use it when one private VM must be reachable from outside. The VM is on
vpc-b-private with 172.16.20.10/26, gateway 172.16.20.1. The ESXi host
does the NAT (1:1), without VNA.

#### Assign the External IP

Right-click test-alpine \> Assign External IP, then OK. Here NSX gave
10.1.7.224.

<a class="shot" href="images/image87.jpg"><img src="images/image87.jpg" alt="Assign External IP to test-alpine" style="width:75%" loading="lazy"></a>

> 10.1.7.224 is the first free address of the block after the public
> subnet. It is used alone (/32), so it is a normal address even though
> it ends a /27. It works in both directions: the VM goes out with it,
> and the outside can open a connection to it.

#### Test

<a class="shot" href="images/image88.png"><img src="images/image88.png" alt="Traceroute from the private VM" style="width:75%" loading="lazy"></a>

A packet capture on the uplink of the host proves the NAT. Addresses are
in hexadecimal: 0a01 07e0 = 10.1.7.224.

```text
pktcap-uw --uplink vmnic0 --dir 2 --vlan 22 -c 2
```

<a class="shot" href="images/image89.jpg"><img src="images/image89.jpg" alt="Packet capture, source 10.1.7.224" style="width:75%" loading="lazy"></a>

## Scenario 3: Distributed with VNA

<a class="shot" href="images/image90.png"><img src="images/image90.png" alt="Scenario 3, path of the packet" style="width:100%" loading="lazy"></a>

### Technical diagram

Left: the logical view, as in the VMware documentation. Right: where
each router really runs in the lab. The VNA can also run on another
host: the packet then reaches it in a Geneve tunnel.

<a class="shot" href="images/image91.png"><img src="images/image91.png" alt="Scenario 3, logical and physical view" style="width:100%" loading="lazy"></a>

### Values used

| **Object**              | **Name**        | **Value**                                          |
|-------------------------|-----------------|----------------------------------------------------|
| **External IP block**   | ext-block-vna   | 10.1.8.64/26                                       |
| **External Connection** | ext-dtgw-vlan23 | VLAN 23, gateway 10.1.8.1/25                       |
| **Transit Gateway**     | tgw-dist-vna    | Distributed VLAN Connection                        |
| **VNA cluster**         | vnacl-wld01     | vna-wld01-01a, 10.1.1.194                          |
| **VPC**                 | vpc-c           | private block 172.16.40.0/24                       |
| **Subnet**              | vpc-c-private   | Private - VPC, 172.16.40.0/26, gateway 172.16.40.1 |
| **VM**                  | test-alpine     | 172.16.40.10/26                                    |

The block, the External Connection and the VNA cluster come from the
Preparation chapter.

### Build it in vCenter

#### Create the Transit Gateway

Virtual Private Clouds \> Actions \> New Transit Gateway.

<a class="shot" href="images/image92.jpg"><img src="images/image92.jpg" alt="New Transit Gateway tgw-dist-vna" style="width:80%" loading="lazy"></a>

#### Select the connection and the block

Use Existing: both objects are ready.

<a class="shot" href="images/image93.jpg"><img src="images/image93.jpg" alt="Existing connection ext-dtgw-vlan23 and block ext-block-vna" style="width:100%" loading="lazy"></a>

#### Select the VNA and turn on the NAT

This page is the difference with scenario 2.

<a class="shot" href="images/image94.jpg"><img src="images/image94.jpg" alt="VNA cluster selected and Default Outbound NAT on" style="width:100%" loading="lazy"></a>

> **Default Outbound NAT** creates one SNAT rule per VPC: all its
> private VMs leave with the same address, taken from ext-block-vna. It
> only works outward: nobody outside can open a connection to these VMs.
> To publish one of them, use an External IP or a DNAT rule.

#### Check the profile

Virtual Private Clouds \> Configure \> Connectivity Profiles.

<a class="shot" href="images/image95.jpg"><img src="images/image95.jpg" alt="Connectivity profile with VNA, N-S Services and NAT on" style="width:100%" loading="lazy"></a>

> **N-S Services** must be On, otherwise the VNA does no NAT. Without a
> VNA (scenario 2), Broadcom recommends leaving it Off.

#### Create the VPC

Virtual Private Clouds \> Actions \> New VPC. Name: vpc-c.

<a class="shot" href="images/image96.jpg"><img src="images/image96.jpg" alt="New VPC vpc-c" style="width:100%" loading="lazy"></a>

#### Create the private subnet

vpc-c \> Actions \> New Subnet.

<a class="shot" href="images/image97.jpg"><img src="images/image97.jpg" alt="New subnet vpc-c-private" style="width:100%" loading="lazy"></a>

<a class="shot" href="images/image98.jpg"><img src="images/image98.jpg" alt="Advanced settings of the subnet" style="width:100%" loading="lazy"></a>

> **Private - VPC**: the subnet is known only inside vpc-c, so the same
> range can be reused in another VPC. **Private - Transit Gateway**, the
> third choice, would also make it reachable by the other VPCs of the
> Transit Gateway, without NAT.

#### Look at the services subnet

NSX creates it by itself. It joins the gateway of vpc-c (DR, in the
host) to the VNA (SR).

<a class="shot" href="images/image99.jpg"><img src="images/image99.jpg" alt="Services Subnet, gateway 100.64.32.1/24" style="width:100%" loading="lazy"></a>

> 100.64.0.0/10 is a range reserved for the internal links of operators
> (RFC 6598). NSX uses it for its own links between routers. Do not use
> it elsewhere in your network.

#### Connect test-alpine to vpc-c-private

Hosts and Clusters \> right-click test-alpine \> Edit Settings \>
Network adapter 1 \> Browse. Select the segment, click OK, then OK
again.

<a class="shot" href="images/image100.jpg"><img src="images/image100.jpg" alt="Selecting vpc-c-private as the network of the VM" style="width:100%" loading="lazy"></a>

#### Give the VM its address

In the console of test-alpine:

```text
ip addr flush dev eth0
ip addr add 172.16.40.10/26 dev eth0
ip route add default via 172.16.40.1
```

The gateway is the VPC gateway, never the HoloRouter. These commands are
lost when the VM restarts.

### Test it

```text
ping -c 2 172.16.40.1
ping -c 4 10.1.8.1
traceroute -n -m 6 10.1.8.1
```

<a class="shot" href="images/image101.png"><img src="images/image101.png" alt="Ping results of scenario 3" style="width:80%" loading="lazy"></a>

<a class="shot" href="images/image102.png"><img src="images/image102.png" alt="Traceroute of scenario 3, 5 hops" style="width:80%" loading="lazy"></a>

### Follow the routes

The gateway of the VPC is crossed twice: once before the NAT, once
after.

<a class="shot" href="images/image103.png"><img src="images/image103.png" alt="Scenario 3, routing path outbound and return" style="width:100%" loading="lazy"></a>

### Check the NAT

In vCenter: vpc-c \> Configure \> Services \> NAT.

<a class="shot" href="images/image104.jpg"><img src="images/image104.jpg" alt="Automatic SNAT rule of vpc-c" style="width:100%" loading="lazy"></a>

On the uplink of the host, the packet already has its new address: 0a01
0840 = 10.1.8.64.

```text
pktcap-uw --uplink vmnic0 --dir 2 --vlan 23 -c 2
```

<a class="shot" href="images/image105.jpg"><img src="images/image105.jpg" alt="Packet capture, source 10.1.8.64" style="width:100%" loading="lazy"></a>

### See it inside the VNA and the ESXi host

On the VNA (get gateways):

<a class="shot" href="images/image106.jpg"><img src="images/image106.jpg" alt="SR of vpc-c on the VNA" style="width:100%" loading="lazy"></a>

On the ESXi host of the workload domain that runs the test VM, the
forwarding table of the DR of vpc-c:

<a class="shot" href="images/image107.jpg"><img src="images/image107.jpg" alt="Forwarding table of the DR of vpc-c" style="width:100%" loading="lazy"></a>

> The table does not show the detour by the VNA for the outgoing private
> traffic. It shows the two other parts of the path: the default route
> used **after** the NAT, and 10.1.8.64/32 through the VNA, used by the
> answers.

The segments known by the host:

<a class="shot" href="images/image108.jpg"><img src="images/image108.jpg" alt="Segments of scenario 3 on the ESXi host" style="width:100%" loading="lazy"></a>

## Results and choice

|                               | **1. Centralized**                                        | **2. Distributed**                                           | **3. Distributed with VNA**                                         |
|-------------------------------|-----------------------------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------------|
| **Ping to the HoloRouter**    | 4/4                                                       | 3/3                                                          | 4/4                                                                 |
| **Hops**                      | 4                                                         | 3                                                            | 5                                                                   |
| **Path**                      | 10.150.0.1 \> 100.64.0.0 \> 169.254.64.1/.2 \> 10.1.7.129 | 10.1.7.193 \> 100.64.0.0 \> 10.1.8.1                         | 172.16.40.1 \> 100.64.32.3 \> 100.64.32.1 \> 100.64.0.0 \> 10.1.8.1 |
| **How the answer comes back** | BGP route on the HoloRouter                               | ARP on VLAN 22                                               | ARP on VLAN 23, then the VNA undoes the NAT                         |
| **DR in the ESXi host**       | vpc-a, tgw-centralized                                    | vpc-b, tgw-distributed                                       | vpc-c, tgw-dist-vna                                                 |
| **SR**                        | On the Edge nodes                                         | None                                                         | On the VNA                                                          |
| **Choose it when**            | You need the Tier-0 and BGP with the physical network     | The VMs can have an address of the VLAN and you want no Edge | Many private VMs only need to go out, and you want no Edge          |

### From the lab to production

| **Subject**            | **In this lab**                          | **Good practice (Broadcom)**                                                                                           |
|------------------------|------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| **Edge nodes**         | 2                                        | At least 2. Tier-0 in active/active when it carries no stateful service                                                |
| **BGP**                | 2 VLANs, one router                      | 2 VLANs, each toward a different physical switch. BFD enabled. Accept only the default route from the physical network |
| **VNA**                | 1 node                                   | 2 nodes                                                                                                                |
| **External IP block**  | /23, /26 and /26                         | /24 or larger preferred. Exclude the addresses already in use                                                          |
| **External VLAN**      | Only the HoloRouter and NSX              | No server on it. ICMP redirects disabled on the gateway                                                                |
| **Several tenants**    | One VPC per Transit Gateway, policy None | Isolated or Community policy, or one Transit Gateway per tenant                                                        |
| **Type of connection** | One type per Transit Gateway             | A Transit Gateway cannot mix centralized and distributed connections                                                   |

### Broadcom references

- [Centralized Connectivity Model](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/design/design-library/workload-connectivity-designs/centralized-connectivity-model.html)

- [Distributed VLAN Connectivity Model](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/design/design-library/workload-connectivity-designs/distributed-vlan-connectivity-model.html)

- [External Connections](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/advanced-network-management/virtual-private-cloud-in-nsx/external-connections.html)

- [Transit Gateways](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/advanced-network-management/virtual-private-cloud-in-nsx/transit-gateways.html)

- [Create a Virtual Network Appliance Cluster](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/advanced-network-management/setting-up-network-connectivity/set-up-distributed-network-connectivity/create-a-virtual-network-appliance-cluster.html)

- [Create a Virtual Private Cloud in vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/building-your-private-cloud-infrastructure/managing-virtual-private-clouds-in-vcenter/add-a-virtual-private-cloud-in-vcenter.html)

- [Configure a Connectivity Policy](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/building-your-private-cloud-infrastructure/managing-virtual-private-clouds-in-vcenter/add-a-connectivity-policy.html)

- [KB 436988: routes of the Transit Gateway not announced by BGP](https://knowledge.broadcom.com/external/article/436988/ospfbgp-route-advertisement-failure-from.html)

- [Blog: VPC Networking, Part 2, IP blocks, subnets and NAT](https://blogs.vmware.com/cloud-foundation/2026/11/19/vcf-9-1-vpc-networking-part-2-ip-blocks-external-connections-transit-gateways-subnets-and-nat/)

- [Blog: VPC Networking, Part 3, the Distributed Transit Gateway](https://blogs.vmware.com/cloud-foundation/2026/11/22/vcf-9-1-vpc-networking-part-3-the-distributed-transit-gateway/)

- [Blog: VPC Networking, Part 5, connectivity policies](https://blogs.vmware.com/cloud-foundation/2026/12/09/vcf-9-1-vpc-networking-part-5-four-gates-for-vpc-traffic/)

- [Blog: Simpler VPC Connectivity Control (licence note)](https://blogs.vmware.com/cloud-foundation/2026/05/15/vcf-networking-9-1-simpler-vpc-connectivity-control/)

- [Blog: VPC Distributed Network Connectivity (ARP and MAC of the VM)](https://blogs.vmware.com/cloud-foundation/2025/06/25/vpc-distributed-network-connectivity-no-nsx-edge-vms/)
