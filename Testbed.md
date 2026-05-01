This page describes the physical and virtual testbed used to validate SpaceZilla’s behavior in delay‑tolerant networking environments. It includes hardware details, remote access instructions, test scenarios, expected outputs, and additional notes for future contributors.

---

## Contents
* [Overview](#overview)
* [Local Testbed Setup](#local-testbed-setup)
* [JPL Testbed](#jpl-testbed)
  * [Remote Access](#remote-access)
  * [IP Configuration](#ip-configuration)
* [Test Scenarios](#test-scenarios)
* [Expected Outputs](#expected-outputs)
* [Testbed Specifications & Additional Information](#testbed-specifications--additional-information)

---

## Overview
<!-- Purpose of the testbed -->
The testbed provides an accessible simulation environment for testing SpaceZilla functionalities within different predefined scenarios. Through the testbed, we can showcase the behavior of SpaceZilla and its accuracy to our expected outcomes, ensuring that our application meets the quality standards for a file transfer protocol deployed within a high-latency, delay-prone network. Configuration, management, and maintenance over the testbed and its components/sub-components are handled by a corresponding testbed sub-team, of whom concurrently oversee the integration pipeline automation (DevOps Workflow) regarding feature development.

Our testbed architecture follows similarly to that of last year's project, SMTP Gatewaying Across Delay Tolerant Networks (2024-2025), where each of the Raspberry PI boards act as an active/inactive node within a delay-tolerant network with the purpose of representing a typical network that utilize LEO (Low Earth Orbit) and MEO (Medium Earth Orbit) to establish connections to deployed spacecraft and prospective Lunar/Martian endpoints. Due to the conditions that are commonly found within deep-space transmission, the testbed is designed to simulate high latency times and packet loss. The Raspberry PI cluster has ION (Interplanetary Overlay Network) installed through PyION as well as CFDP (CCSDS File Transfer Protocol) to accomadate the dependencies that SpaceZilla is reliant on.

The testbed itself is comprised of a physical cluster of **4 Raspberry PI 5** boards, **1 NetGear GS308** switch, and **1 GL.iNet Slate 7 (GL-BE3600)** router. 
- Each Raspberry PI board uses **Ubuntu 24.04.02 LTS** as its operating system at the time of writing this.
- The NetGear Switch provides link capabilities to establish a working layer 2 interconnection structure.
- The Gl.iNet router provides routing capabilities to allow external secured network access for each node.

## Local Testbed Setup
<!-- How to run ION locally for testing -->
Refer to the [CFDP Primer](https://docs.google.com/document/d/1-qQO7-bckqFJY9f6TjFUvzCOPbOpdX1l-IzOMxJQMTo/edit?tab=t.0) for local testbed setup.
For the most optimal setup, your personal device should run the latest version of Ubuntu. You may also run a VM to virtualize an Ubuntu operating system to setup ION on your personal device. Ensure that you consistently save your VM images any time you close your VM as leaving a VM image unsaved may lead to unintended behavior.

## JPL Testbed
<!-- How to connect to or simulate JPL testbed -->
Using the testbed is as easy as simply showing up to the Advanced Electronics Lab on campus and going to the station with our network rack present (if it's still there of course and hasn't been discarded). The Raspberry PI connected to the monitor should always be on so you should be able to turn on the monitor and login to the PI.

### Remote Access

If you cannot access the testbed physically, there is a remote connection option put in place using TailScale. We use TailScale in order to establish a secure connection to the testbed without the need for your device to exist within the localized network the testbed exists within.

To connect to the testbed remotely:
1. Download the TailScale client and create an account using your personal email or your GitHub credentials.
> [!NOTE]
> CSULA has created their own TailScale subnetwork for other students/faculty to connect to, thus using your school email will prohibit you from joining any other TailScael subnetworks not managed by the university. 
2. Provide your email or GitHub handle (should be in the form of `github-username@github`, where `github-username` is your username on your GitHub account) to the individual administrating the tail-net. 
3. TailScale primarily is driven through its browser client. To access the testbed's tail-net, go to ["TailScale"](https://tailscale.com/).
4. Connect to the testbed via SSH using `ssh device-name@device_ip`, where `device-name` is the name given to the device (found under the `Machines` tab) and `device-ip` is the IP provided to that specified device (should be in the form of `100.X.X.X`).
> [!NOTE]
> We designed the tail-net to have chained-access between all nodes in the testbed under the basis of security and to avoid complicating remote usage. You should only remote into the `Earth` node then subsequently remote into any of the other three nodes to access those other nodes.

Also, the most common issue regarding TailScale is that the Earth node may disconnect from the tail-net (either from being powered off or some other system reconfiguration done on that node). To resolve this, run `ssh tailscale up` to bring the node back online within the tail-net.

### IP Configuration

As per last year's project's wiki:
| Hostname | IP Address | user | Description |
| - | - | - | - |
| rpi503 | 192.168.1.3 | earth | Earth non-gateway |
| rpi504 | 192.168.1.4 | dtn | Earth Gateway (ipn:4) |
| rpi505 | 192.168.1.5 | dtn | Mars Gateway (ipn:5) |
| rpi506 | 192.168.1.6 | mars | Mars non-gateway |

> [!NOTE]
> [Section 4.4 of the IPNSIG SSI Architecture and Governance Report](https://drive.google.com/file/d/1anMcVEqXjNtk5gdo_qce28SowusXKkfi/view) concludes that "IPv6 should be the only IP version used in space" (p. 17). Ideally, the Mars hosts should only have IPv6 addresses, but as of v4.1.3s, ION does not support IPv6 addresses, so IPv4 is used for convenience.


## Test Scenarios
<!-- List of test cases -->
Our test cases that we opted for are centered around the premise of testing our application within celestial network environments. As such, the following test cases all test for file transmission capabilities between expected node-to-node structures along with other common network configurations that may be present.
Test Cases:

1. Local GUI to GUI
2. Local GUI -> Unknown Node -> Local GUI
3. Local GUI -> Unknown Node -> Unknown Node -> Local GUI
4. Local GUI to Separate VLAN to GUI
5. Local GUI to External GUI (Separate Public Network)

## Expected Outputs
<!-- What correct behavior looks like -->
For all expected output, it is assumed that both end devices and intermediary nodes have the latest version of their respective operating system as well as all necessary frameworks and libraries necessary to operate within an ION environment.

1. Localized file transfer between GUI to GUI should operate normally with no delays or errors.
2. File transfer from one local GUI to another is expected to have no delay best case scenario and minimal delay (assuming the unknown node has optimal throughput capabilities). Send and receiving files should fully transmit, transmission pauses should occur with minimal propagation delay, and contact list updates should happen within a acceptable time frame.
3. Similar to 2 with propagation and transmission delay times increased to a moderate level relative to the distance that these nodes are located at (simulated through predefined time delays).
4. Transmission of a file via a VLAN should work similarly to that of 1, where all nodes/devices in the VLAN (assuming there exists more than one node/devices) should propagate throughout the VLAN within a acceptable time frame. 
5. A localized GUI to a separate GUI that exists within a another network is dependent on the configuration, topology, and size of the network a file will be transmitting through in between both endpoints. All functionalities of the GUI should operate as normal with variable transmission and propagation delays dependent on the aforementioned parameters. 

## Testbed Specifications & Additional Information
- Raspberry PI 5 (x 4)
- NetGear GS308
- GL.iNet Slate 7 (GL-BE3600)
- 120 cm RJ45 CAT-6 Ethernet Patch Cable
- 14.5 cm RJ45 CAT-6 Ethernet Patch Cable (x 4)
- USB-C to USB-C Power Cables (x 5)
- 12V 0.5A AC/DC Power Adapter 
- Dell SE2722HX 27" Full HD Monitor
- Dell SK-8115 Wired Mechanical Keyboard
- Acer MOANUOA Wired Mouse (M-0037-O)
- PLA Filament Network Rack Frame with Internally Threaded Bolt Holes
- PLA Filament Raspberry PI 5 Rack Mount Insert (x 4)
- PLA Filament Rack Mount Faceplate
- PLA Filament Rack Mount Faceplate Cover (x 4)
- PLA Filament NetGear GS308 Rack Mount
- PLA Filament GL.iNet Slate 7 Rack Mount
- Button Head Socket Screw (0.5 cm diameter, 2 cm length) (x 16)
- Flat Head Socket Screw (0.3 cm diameter, 1 cm length) (x 8)
- Screw Washer (1 cm diameter) (x 10)
- Hex Nut (0.8 cm width vertex-to-vertex) (x 16)

---

### Notes for Future Contributors
Feel free to modify or improve the physical testbed if you have access. The current setup is a major improvement over previous years, but there is still room for enhancements such as:

- Cleaner wire management  
- Expanded rack space  
- Additional mounts or modular components  

---
## Next steps

After reviewing the Testbed page, you may want to continue with:

* [[Architecture and design]] — how SpaceZilla’s containerized node service operates  
* [[Development guide]] — developer setup, architecture internals, and testing workflow  
* [[Feature development guide]] — how to add new GUI, backend, and IPC features  
* [[DevOps and GitOps Workflow]] — CI/CD pipeline, branching strategy, and integration practices  

These pages provide the broader context needed to understand how SpaceZilla is developed, tested, and validated across both local and physical testbed environments.

