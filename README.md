# Hospital Network Lab: VLAN Segmentation & ACL Validation

**Status: in progress.** Design is done; build and testing are under way.
Built from scratch in Cisco Packet Tracer. No employer configs, device
names, client data or diagrams are used.

## Goal
Model a hospital LAN where clinical systems, medical devices, CCTV,
VoIP, guest Wi-Fi and servers are segmented, then prove with tests that
allowed traffic works and forbidden traffic is blocked.

## Tools
Cisco Packet Tracer, Cisco IOS CLI, Git/GitHub

## Planned design (single site)
One router (router-on-a-stick) and one switch. Each VLAN has its own
/24 subnet and gateway at .1.

| VLAN | Purpose | Subnet |
|------|---------|--------|
| 10 | Clinical workstations | 10.10.10.0/24 |
| 20 | Medical devices | 10.10.20.0/24 |
| 30 | CCTV | 10.10.30.0/24 |
| 40 | VoIP | 10.10.40.0/24 |
| 50 | Guest | 10.10.50.0/24 |
| 60 | Servers (HIS/PACS) | 10.10.60.0/24 |
| 99 | Management | 10.10.99.0/24 |

## Intended access policy
- Clinical and medical devices -> servers: allow
- CCTV -> its recorder only; CCTV -> clinical/medical: deny
- Guest -> internet only; guest -> any internal network: deny
- VoIP -> call server and other VoIP: allow
- Management reachable only from the management VLAN

Every "should fail" case is tested as well as every "should work" case.

## Roadmap
- [ ] VLANs, access ports and trunk
- [ ] Inter-VLAN routing (router-on-a-stick)
- [ ] DHCP
- [ ] ACLs implementing the policy
- [ ] Pass/fail test table with screenshots
- [ ] Saved configs and topology diagram
- [ ] Later: second site with site-to-site IPsec, scripted config
      backups and automated tests

## Repo layout (as it fills in)
- `lab/` Packet Tracer file
- `configs/` router and switch configs
- `diagrams/` topology
- `tests/` test plan and results
- `docs/` IP plan and policy notes

## Limitations
Simulated environment only; Packet Tracer does not model every real
device behaviour. Results will be documented as tested, not assumed.
