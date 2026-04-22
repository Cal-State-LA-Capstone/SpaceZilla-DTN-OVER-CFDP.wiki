This page provides an overview of the SpaceZilla project, including its purpose, technical context, and the technologies used to implement the system. Readers unfamiliar with CFDP, ION, or the project’s goals should begin here.

## Contents
* [Overview](#overview)
* [Project goals](#project-goals)
* [System summary](#system-summary)
* [Background](#background)
  * [CFDP](#cfdp)
  * [ION](#ion)
  * [pyion](#pyion)
  * [PySide6](#pyside6)

## Overview
SpaceZilla is a graphical user interface designed to interact with the CCSDS File Delivery Protocol (CFDP) as implemented by the Interplanetary Overlay Network (ION). The system enables users to initiate, monitor, and manage CFDP file transfers through an intuitive interface rather than through command‑line tools or low‑level scripts. The project was developed as part of a senior design collaboration with the Jet Propulsion Laboratory.

## Project goals
The primary goals of SpaceZilla are listed below.

* Provide a user‑friendly interface for initiating CFDP file transfers.
* Display real‑time status updates for ongoing and completed transactions.
* Integrate directly with ION through the pyion Python bindings.
* Support both local and remote testbed environments.
* Offer a modular architecture that can be extended by future teams.

These goals were selected to improve usability, reduce operator error, and support instructional and research use cases.

## System summary
SpaceZilla consists of two major components: a backend layer that communicates with ION through pyion, and a frontend layer implemented with PySide6. The backend handles CFDP requests, responses, and event processing. The frontend displays transfer information, logs, and configuration options. Communication between the two layers is performed through a structured interface that isolates protocol logic from user interface logic.

The system is intended to support both Class 1 (unacknowledged) and Class 2 (acknowledged) CFDP operations, depending on the configuration of the underlying ION node.

## Background

### CFDP
The CCSDS File Delivery Protocol (CFDP) is a standardized protocol used for reliable and unreliable file transfers in space communication environments. It supports features such as transaction metadata, reliability modes, and checkpointing. CFDP is widely used in mission operations where intermittent connectivity and long delays are expected.

### ION
The Interplanetary Overlay Network (ION) is an open‑source implementation of Delay/Disruption Tolerant Networking (DTN) developed by NASA’s Jet Propulsion Laboratory. ION includes a CFDP engine that enables automated file transfers between nodes in a DTN environment. SpaceZilla interacts with this engine to initiate and monitor CFDP transactions.

### pyion
pyion is a Python interface for interacting with ION services. It provides bindings for CFDP operations, event monitoring, and node configuration. SpaceZilla uses pyion to send CFDP requests, receive transaction updates, and access ION’s internal state.

### PySide6
PySide6 is the official Python binding for the Qt 6 framework. It is used to implement the SpaceZilla graphical interface. PySide6 provides widgets, layouts, and event‑driven mechanisms that allow the application to display CFDP activity in real time.

