The frontend is the user-facing layer of SpaceZilla, built with **PySide6** and designed to provide a clean, intuitive, and responsive interface for interacting with the containerized ION node. This page outlines the structure of the GUI, its communication patterns, and how UI updates are handled.

---
## Contents
* [Overview](#overview)
* [UI Layout](#ui-layout)
  * [Node Picker](#node-picker)
  * [Main Window](#main-window)
  * [GUI Evolution Summary](#gui-evolution-summary)
* [Signal/Slot Architecture](#signalslot-architecture)
  * [Outbound Signals (GUI → Controller)](#outbound-signals-gui--controller)
  * [Inbound Signals (Controller → GUI)](#inbound-signals-controller--gui)
* [Updating the UI](#updating-the-ui)
* [Repository Structure (Frontend Components)](#repository-structure-frontend-components)
* [Next steps](#next-steps)

---
<!-- Add images of the GUI here -->

## Overview
The GUI layer is responsible for:

- Presenting a user-friendly interface for file transfers, node configuration, and monitoring  
- Simplifying common actions while keeping advanced controls accessible  
- Ensuring consistent, responsive behavior across platforms  
- Communicating user actions to the Controller and backend through a clean signal/slot architecture  

The frontend team’s design goals were:

- **Simplify common actions** (sending files, selecting nodes, viewing contacts)  
- **Streamline advanced configuration** (settings, themes, node metadata)  
- **Maintain consistency and safety** across all GUI interactions  

The GUI evolved through multiple iterations, each improving usability, clarity, and workflow efficiency.

---

## UI Layout

### Node Picker
Located in `frontend/node_picker.py` and defined visually in `NodePickerDialog.ui`.

Responsibilities:
- Allow the user to select or create a node  
- Validate node metadata  
- Pass node configuration to the Controller  

### Main Window
Located in `frontend/SpaceZilla_ver0/spacezilla_main.py`  
UI generated from `ui_spacezilla.py` (auto-generated from Qt Designer).

Key components:

- **File Explorer Panel**  
  In-window browsing of local files for sending via CFDP.

- **Contact List Panel**  
  View, search, add, edit, and delete contacts.  
  Final GUI version merges the destination bar with the contact search bar.

- **Action Buttons**  
  - Send File  
  - Pause / Resume / Cancel (icons may not render in WSL)  
  - Settings  
  - Refresh  

- **Status + Logging Area**  
  Displays transfer progress, node state, and backend messages.

### GUI Evolution Summary

**Initial GUI Version**
- Separate Source and Destination windows  
- Settings button added  
- File filters replaced with search bars  

**Second GUI Version**
- Removed Destination window  
- Contact list visible on main page  
- In-window file explorer  
- Improved visibility of key actions  

**Final GUI Version**
- Dark mode  
- Combined destination bar + contact search  
- Full contact management (add/edit/delete)  
- Polished layout and improved responsiveness  

Across all versions, the core feature remained:  
**sending a file from one node to another using CFDP.**

---

## Signal/Slot Architecture

The GUI communicates with the backend through the **Controller (API)** using Qt’s signal/slot system.

### Outbound Signals (GUI → Controller)
Examples include:

- `send_file_requested(path, destination)`  
- `node_selected(node_config)`  
- `contact_added(contact)`  
- `pause_transfer()` / `resume_transfer()` / `cancel_transfer()`  

These signals are emitted from GUI widgets and handled by the Controller.

### Inbound Signals (Controller → GUI)
The Controller emits signals back to the GUI to update the interface:

- `transfer_progress(percent)`  
- `transfer_complete()`  
- `backend_error(message)`  
- `node_ready()`  
- `contact_list_updated()`  

This keeps the GUI reactive and decoupled from backend logic.

### Why this matters
- The GUI never directly calls backend functions  
- The Controller acts as the mediator  
- The architecture remains modular, testable, and safe  

---

## Updating the UI

Backend events update the GUI through:

1. **Qt signals emitted by the Controller**  
2. **Slots defined in `spacezilla_main.py`**  
3. **UI refresh functions** that update widgets, tables, and status bars  

Examples:

- When a file transfer progresses, the backend emits a progress update → Controller forwards it → GUI updates the progress bar.  
- When a contact is added, the backend updates the store → Controller emits `contact_list_updated` → GUI refreshes the contact list panel.  
- When the containerized ION node becomes ready, the Controller emits `node_ready` → GUI unlocks CFDP actions.  

This ensures the GUI always reflects the true state of the system.

---

## Repository Structure (Frontend Components)

Relevant frontend files:

```
frontend/
├── init.py                  — GUI entry points (show_node_picker, show_main_window)
├── node_picker.py           — Node Picker dialog logic
├── NodePickerDialog.ui      — Qt Designer file for Node Picker
├── SpaceZilla_ver0/
│   ├── spacezilla_main.py   — Main window logic
│   ├── ui_spacezilla.py     — Auto-generated UI (do not edit)
│   ├── SpaceZilla_ver0.ui   — Main window Qt Designer file
│   └── ... (additional dialogs)
└── test_frontend.py         — Legacy test harness
```

The GUI is fully modular:
- `.ui` files define layout  
- Python files define logic  
- Auto-generated files should never be edited manually  


---

## Next steps

After reviewing the Frontend page, you may want to continue with:

* [[Feature development guide]] — adding new dialogs, widgets, and actions  
* [[Development guide]] — understanding the full startup flow  
* [[Architecture and design]] — how the GUI interacts with the Controller and backend  

These pages provide the context needed to extend and maintain the GUI effectively.

---
