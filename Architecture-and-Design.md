## Architecture & Design (With Docker)
### Containerized ION Node Service + Controller‑Driven Runtime

This section describes the full SpaceZilla architecture **with Docker**, based on the current production design. Each SpaceZilla instance manages its own containerized ION node, coordinated by the Controller through IPC, backend adapters, and a structured initialization pipeline.

---

## Contents
* [High‑Level Overview](#high-level-overview)
* [Step‑by‑Step Initialization Flow](#step-by-step-initialization-flow)
  * [Step 00 — Application Startup](#step-00--application-startup)
  * [Step 01 — Frontend Initialization](#step-01--frontend-initialization)
  * [Step 02 — Node Picker Input](#step-02--node-picker-input)
  * [Step 03 — Backend Initialization via Facade + PyionAdapter](#step-03--backend-initialization-via-facade--pyionadapter)
  * [Step 04 — Containerized ION Node Ready](#step-04--containerized-ion-node-ready)
* [Component Responsibilities](#component-responsibilities)
* [Local Items & Configuration](#local-items--configuration)
* [Why Docker?](#why-docker)
* [Additional Enhancements for This Page](#additional-enhancements-for-this-page)

---

<img width="712" height="670" alt="with_docker" src="https://github.com/user-attachments/assets/c5efba9a-e0aa-410e-b4a0-bdad0f55a7d4" />


## High‑Level Overview

With Docker enabled, SpaceZilla uses a **per‑node container model**:

main.py
→ Controller (API + IPC)  
→ frontend/init.py  
↔ Node Picker Input  
→ backend/init.py + backendfacade + PyionAdapter  
→ Container → ion_server.py → ION  
↔ Local Items (settings, contacts, themes, ionstart.rc)  


The Controller is the central orchestrator, but the backend manages a **containerized ION runtime** instead of a system‑level ION installation.

---

## Step‑by‑Step Initialization Flow

### Step 00 — Application Startup
`main.py` launches the application and starts a **new node service**.

It creates the **Controller (API + IPC)**, which becomes the central coordinator for:
- GUI lifecycle  
- Backend lifecycle  
- Container lifecycle  
- IPC communication  

---

### Step 01 — Frontend Initialization
The Controller loads:

- `frontend/__init__.py`  
- The Node Picker window  
- UI resources and themes  

This prepares the GUI for user interaction.

---

### Step 02 — Node Picker Input
The user selects or creates a node.

The Node Picker provides:
- Node ID  
- Node configuration  
- Storage paths  
- Theme + settings  
- Contact list  
- Any additional runtime parameters  

This input is passed back to the Controller through IPC.

---

### Step 03 — Backend Initialization via Facade + PyionAdapter
The Controller sends the Node Picker input to the backend through the **Controller (API) IPC**.

The backend pipeline includes:

- **backend/__init__.py** — core backend logic  
- **backendfacade** — stable interface between Controller and backend  
- **PyionAdapter** — prepares ionstart.rc, config, and container environment  

The backend loads **Local Items**:
- Settings  
- Contact list  
- Themes  
- `ionstart.rc` template fields  

Then it prepares and launches the container.

---

### Step 04 — Containerized ION Node Ready
The backend starts:

Container → ion_server.py → ION

Once the container is running:
- ION signals readiness  
- The Controller receives the “ready” state  
- The GUI transitions into operational mode  
- CFDP features unlock (queueing files, monitoring transfers, etc.)

At this point, the node is fully operational.

---

## Component Responsibilities

### Controller (API + IPC)
- Orchestrates the entire startup flow  
- Manages IPC between GUI and backend  
- Spawns and stops containers  
- Coordinates all runtime components  

### Frontend
- Node Picker  
- Main window  
- User interaction  
- Sends requests to Controller  

### Backend + Facade + PyionAdapter
- Builds/starts/stops containers  
- Generates ionstart.rc  
- Loads local settings  
- Manages ION/PyION integration inside the container  

### Container (ion_server.py)
- Runs ION inside an isolated environment  
- Provides predictable DTN behavior  
- Communicates readiness back to the Controller  

---

## Local Items & Configuration

The Controller and backend both interact with local configuration files:

- **settings.json**  
- **contact list**  
- **themes**  
- **ionstart.rc** (generated per node)  

These files define the node’s identity, appearance, and ION behavior.

---

## Why Docker?

Docker provides:
- **Isolation** — each node has its own container  
- **Reproducibility** — identical ION environments across machines  
- **Safety** — no system‑wide ION installation required  
- **Portability** — works across Linux, macOS, Windows  
- **Clean lifecycle** — containers start and stop with the Controller  

This architecture is significantly more robust than the non‑Docker version.

---

## Related pages

* [[Development guide]] — developer setup, architecture internals, testing, and environment details  
* [[Feature development guide]] — how to add new GUI features, backend logic, IPC endpoints, and persistent data  
* [[Backend (pyion integration)]] — details on how PyION, rc generation, and backend adapters integrate with the container  
* [[Frontend (PySide6 GUI)]] — structure of the GUI, Node Picker behavior, and UI event flow  
* [[DevOps and GitOps Workflow]] — branching strategy, CI/CD pipeline, and team workflow for merging changes  
* [[Testbed]] — how integration and E2E tests run across multiple nodes and containers  

These pages provide broader context needed to understand how SpaceZilla is built, extended, tested, and maintained across the entire development lifecycle.

---
