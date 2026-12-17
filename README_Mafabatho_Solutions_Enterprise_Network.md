# Mafabatho Solutions -- Enterprise Network Project

A practical enterprise networking lab built in **Cisco Packet Tracer**
to model how a small organisation can connect its departments, provide
shared services and keep its network organised.

This project is part of my networking portfolio. I built it to put the
concepts I have studied into practice: VLANs, trunking, EtherChannel,
inter-VLAN routing, DHCP, static routing and network troubleshooting.

> **Project status:** Implemented. The network owner has confirmed that
> the configurations are complete and the lab is working. Screenshots
> and command outputs should be added to the evidence folder as they are
> captured from Packet Tracer.

------------------------------------------------------------------------

## 1. About the project

Mafabatho Solutions is a simulated small business with several
departments that need access to shared network resources. Instead of
placing every computer in one large network, I separated the departments
into VLANs.

The lab includes:

-   Administration
-   IT
-   Finance
-   Human Resources
-   Guest users
-   A dedicated management network
-   A server network
-   A shared network printer
-   A simulated ISP connection

The aim was to build a network that is easier to manage, troubleshoot
and expand. It also gave me a chance to practise how switches, routers
and network services work together.

## 2. What I wanted to achieve

The main objectives were to:

1.  Separate departments into their own VLANs.
2.  Assign each VLAN its own IP subnet and default gateway.
3.  Carry multiple VLANs across trunk links.
4.  Combine two switch links using LACP EtherChannel.
5.  Enable communication between VLANs using router-on-a-stick.
6.  Provide IP addresses centrally through DHCP.
7.  Use DHCP relay so clients in different VLANs can reach the DHCP
    server.
8.  Give the switches management IP addresses.
9.  Connect the enterprise router to a simulated ISP router.
10. Verify connectivity and practise troubleshooting.

## 3. Network topology

The network uses two routers and two switches.

-   **R1-MAFABATHO** is the enterprise router. It provides the VLAN
    gateways, routes traffic between VLANs and connects to the simulated
    ISP.
-   **R2-ISP** represents the service provider router. It terminates the
    WAN link and has a return route to the enterprise networks.
-   **SW1-CORE** is the core switch. It connects to the enterprise
    router, server, printer and access switch.
-   **SW2-ACCESS** connects the end-user PCs in the different
    departments.
-   **SRV1-MAFABATHO** provides central DHCP services and can provide
    DNS when that service is enabled.
-   **Ten PCs** represent users across the five departments.
-   **One printer** is shared from the Administration VLAN.

Two physical links connect the core and access switches. They are
bundled into one logical EtherChannel connection using LACP.

The enterprise router connects to the core switch using an 802.1Q trunk.
Router subinterfaces provide the default gateway for each VLAN.

## 4. VLAN and IP addressing plan

Each department uses a separate `/24` network.

    VLAN ID VLAN name   Network              Default gateway
  --------- ----------- -------------------- -----------------
         10 ADMIN       `192.168.10.0/24`    `192.168.10.1`
         20 IT          `192.168.20.0/24`    `192.168.20.1`
         30 FINANCE     `192.168.30.0/24`    `192.168.30.1`
         40 HR          `192.168.40.0/24`    `192.168.40.1`
         50 GUEST       `192.168.50.0/24`    `192.168.50.1`
         99 MGMT        `192.168.99.0/24`    `192.168.99.1`
        100 SERVERS     `192.168.100.0/24`   `192.168.100.1`
        999 PARKING     No user subnet       Not applicable

### Infrastructure addresses

  Device/interface     IP address            Purpose
  -------------------- --------------------- --------------------------
  R1 WAN interface     `203.0.113.1/30`      Enterprise side of WAN
  R2 WAN interface     `203.0.113.2/30`      ISP side of WAN
  SW1 management SVI   `192.168.99.2/24`     Core switch management
  SW2 management SVI   `192.168.99.3/24`     Access switch management
  Server               `192.168.100.10/24`   DHCP/DNS server
  Printer              `192.168.10.20/24`    Shared printer

The WAN uses the documentation-only address range `203.0.113.0/30` for
this simulated lab. It is not a real ISP-assigned public address.

## 5. Main technologies used

  -----------------------------------------------------------------------
  Technology                          How it is used in this project
  ----------------------------------- -----------------------------------
  VLANs                               Separate users by department

  802.1Q trunking                     Carry multiple VLANs between
                                      network devices

  LACP EtherChannel                   Bundle two physical switch links
                                      into one logical link

  Router-on-a-stick                   Route traffic between VLANs using
                                      router subinterfaces

  DHCP                                Automatically assign IP settings to
                                      client PCs

  DHCP relay                          Forward DHCP requests from client
                                      VLANs to the central server

  Static routing                      Provide a route between the
                                      enterprise and simulated ISP
                                      routers

  Switch management SVI               Allow management access to the
                                      switches through VLAN 99
  -----------------------------------------------------------------------

## 6. How the network works

### Departmental separation

Each department's PCs connect to access ports assigned to the
appropriate VLAN. This keeps each department in its own broadcast
domain.

### Communication between VLANs

When a PC needs to communicate with a device in another subnet, it sends
the traffic to its default gateway. The router receives the VLAN-tagged
traffic through the trunk, processes it on the matching subinterface and
routes it towards the destination network.

### DHCP addressing

The server has a static address of `192.168.100.10/24`. DHCP pools
provide addresses to the five client VLANs. The router uses
`ip helper-address 192.168.100.10` on the client VLAN subinterfaces to
relay DHCP requests to the server.

The planned client allocation range is `.50` to `.200` in each
department subnet. The server and printer use static addresses.

### WAN routing

R1 and R2 are connected through the `203.0.113.0/30` point-to-point
network. R1 uses a default route towards R2. R2 has a return route for
the enterprise address space.

This demonstrates routing between two simulated networks. It does
**not** provide a live Internet connection.

## 7. Repository structure

The repository is organised so that someone viewing the project can find
the simulation, documentation, configurations and test evidence without
digging through unrelated files.

``` text
Mafabatho-Solutions/
│
├── README.md
│
└── 03-VLAN-and-IP-Configuration/
    │
    ├── documentation/
    │   ├── Mafabatho_Solutions_Enterprise_Network_As_Built_Documentation.pdf
    │   └── Mafabatho_Solutions_Enterprise_Network_As_Built_Documentation.docx
    │
    ├── Packet-Tracer/
    │   └── Mafabatho-Solutions-Enterprise-Network.pkt
    │
    ├── device-configs/
    │   ├── R1-MAFABATHO.txt
    │   ├── R2-ISP.txt
    │   ├── SW1-CORE.txt
    │   └── SW2-ACCESS.txt
    │
    ├── addressing/
    │   └── vlan-ip-addressing-table.md
    │
    └── screenshots/
        ├── topology.png
        ├── vlan-brief-sw1.png
        ├── vlan-brief-sw2.png
        ├── etherchannel-summary.png
        ├── interfaces-trunk.png
        ├── router-interfaces.png
        ├── dhcp-client-ipconfig.png
        └── connectivity-tests.png
```

The names above are a suggested structure. Add the files and screenshots
as you save them; do not leave empty placeholder files that look like
completed evidence.

## 8. How to open the project

1.  Install or open Cisco Packet Tracer.
2.  Clone or download this repository.
3.  Open the `.pkt` file from the `Packet-Tracer` folder.
4.  Inspect the topology and device connections.
5.  Open each router or switch to review its configuration.
6.  Use the verification commands below to check the network.

The project was developed as a Packet Tracer simulation. It is not a
physical production network.

## 9. Verification and troubleshooting

The lab owner has confirmed that the network is working. These commands
are included so that the configuration can be checked again during
demonstrations or future troubleshooting.

### Switch checks

``` text
show vlan brief
show interfaces trunk
show etherchannel summary
show ip interface brief
```

These commands help check VLAN membership, trunk operation, EtherChannel
status and switch management interfaces.

### Router checks

``` text
show ip interface brief
show ip route
```

These commands help check interface status, router subinterfaces and the
routing table.

### PC checks

``` text
ipconfig /all
ping <default-gateway>
ping 192.168.100.10
```

Use the PC checks to confirm that a client has received the correct DHCP
settings and can reach its gateway and the server.

### Suggested test sequence

1.  Check that each PC receives an address from the correct DHCP pool.
2.  Ping the PC's default gateway.
3.  Ping the server at `192.168.100.10`.
4.  Test communication between two PCs in the same VLAN.
5.  Test inter-VLAN communication.
6.  Test the WAN connection between R1 and R2.
7.  Check that the switches' management IP addresses are reachable.
8.  Save screenshots or command output showing the results.

When troubleshooting, start with the basics: check the cable and
interface state, confirm the access-port VLAN, inspect trunk allowed
VLANs, check the router subinterface and DHCP relay, and then review
routing.

## 10. Security and possible improvements

This project demonstrates network segmentation and basic network
services. VLANs help organise and separate traffic, but VLANs by
themselves do not create a complete security policy.

The current project documentation does not claim that Guest users are
blocked from internal resources or that all departmental traffic is
restricted. Those controls should be added and tested before describing
them as implemented.

Possible next improvements include:

-   Configure ACLs to restrict Guest VLAN access to internal networks.
-   Apply least-privilege rules between departmental VLANs.
-   Configure SSH for secure remote device management.
-   Disable Telnet and use strong device credentials.
-   Configure switch port security on suitable endpoint ports.
-   Shut down unused switch ports and place them in VLAN 999.
-   Review trunk allowed-VLAN lists.
-   Add NAT/PAT if Internet access is simulated in a later version.
-   Keep dated backups of the Packet Tracer file and device
    configurations.

These are future enhancements, not features being claimed as complete in
this version.

## 11. What I learned

Building this lab helped me connect the theory of enterprise networking
with the practical work of configuring devices and checking whether the
design behaves as expected.

It gave me practice with:

-   Planning VLANs and IP subnets before configuring devices.
-   Assigning switch ports to the correct VLANs.
-   Configuring trunks and LACP EtherChannel.
-   Setting up router subinterfaces for inter-VLAN routing.
-   Understanding why DHCP relay is needed across VLANs.
-   Using static routes to connect separate networks.
-   Checking device status and troubleshooting connectivity.

The most important part was learning to approach the network as a
complete system. A PC receiving an IP address is only one part of the
job; the gateway, switching path, routing and services all need to work
together.

## 12. Project status and evidence

**Implementation status:** Configurations completed; the project owner
reports that the lab is working.

The following evidence should be included in the repository to make the
implementation easier to review:

-   [ ] Final Packet Tracer topology screenshot
-   [ ] `show vlan brief` from both switches
-   [ ] `show interfaces trunk` from the switches
-   [ ] `show etherchannel summary`
-   [ ] `show ip interface brief` from both routers
-   [ ] `show ip route` from both routers
-   [ ] PC DHCP details showing the correct subnet and gateway
-   [ ] Successful gateway and server ping tests
-   [ ] Successful inter-VLAN test
-   [ ] Successful WAN peer test
-   [ ] Final `.pkt` file
-   [ ] As-built PDF documentation

Only mark an evidence item complete after the screenshot or output has
actually been saved.

## 13. Important note before publishing

Before uploading device configurations to GitHub, check that they do not
contain real passwords, enable secrets, usernames, private keys or other
sensitive information. Replace credentials with safe placeholders.

Also check that the saved Packet Tracer file, port map and documentation
match each other. If the final cabling or interface assignments changed
during implementation, update the documentation before publishing.

------------------------------------------------------------------------

## About this portfolio project

This is an independent networking portfolio project created to practise
and demonstrate enterprise network design and configuration using Cisco
Packet Tracer.

**Project:** Mafabatho Solutions -- Enterprise Network\
**Platform:** Cisco Packet Tracer\
**Focus:** Enterprise switching, routing, VLANs and network services\
**Documentation:** As-built PDF and editable Word document

Thanks for taking the time to look through the project.
