
This page describes how to launch the SpaceZilla application, send files using CFDP, monitor transfers, and interpret CFDP transaction states. It also includes troubleshooting guidance for common issues. Users should complete the installation steps in the Getting started page before continuing.

---

## Contents
* [Launching the GUI](#launching-the-gui)
* [Sending a file](#sending-a-file)
* [Monitoring transfers](#monitoring-transfers)
* [Understanding CFDP states](#understanding-cfdp-states)
* [Troubleshooting](#troubleshooting)

---

## Launching the GUI
<!-- How to start the application -->

SpaceZilla can be launched after all dependencies have been installed and configured. The application is started from the project directory.

To launch the GUI:

python3 main.py

If using uv:

uv run main.py


When the application starts, the main window will load the configured CFDP settings and display the available panels. The interface may include windows for sending files, monitoring transactions, viewing logs, and inspecting node configuration.

If the GUI does not appear, verify that:
* PySide6 is installed correctly  
* pyion can be imported without errors  
* ION is running (if required for your workflow)  

---

## Sending a file
<!-- Steps for initiating a CFDP transaction -->

The file transfer panel allows users to initiate a CFDP transaction from a local node to a remote node. The exact layout may vary depending on the version of the GUI, but the general workflow remains the same.

Typical steps for sending a file:
1. Select the **source file** using the file picker.  
2. Enter the **destination entity ID** (the CFDP destination node).  
3. Enter the **destination file path** (where the file should be stored on the remote node).  
4. Choose the **CFDP class** (Class 1: unacknowledged, Class 2: acknowledged).  
5. Configure optional parameters such as metadata, transmission mode, or checksum behavior.  
6. Click **Send** to initiate the transaction.

After the transfer begins, the transaction will appear in the monitoring panel.  
If the transfer fails immediately, verify that:
* The destination entity ID is correct  
* ION is running on both nodes  
* The file path is valid  
* The local node is configured correctly in ION  

---

## Monitoring transfers
<!-- How to view progress, logs, and status -->

The monitoring panel displays all active and completed CFDP transactions. This panel is used to track progress, view logs, and inspect transaction details.

Common elements include:
* **Transaction list** — shows all transfers with timestamps, file names, and status indicators.  
* **Status column** — displays the current CFDP state (e.g., Active, Completed, Failed).  
* **Progress indicators** — may show bytes sent, percentage completion, or estimated time.  
* **Log viewer** — displays CFDP events, PDUs, and error messages.  
* **Details panel** — shows metadata such as file size, source/destination IDs, and timestamps.

Users can click on a transaction to view more detailed information.  
This is especially useful for debugging failed or stalled transfers.

---

## Understanding CFDP states
<!-- Explanation of key CFDP transaction states -->

CFDP transactions move through several states during their lifecycle. Understanding these states helps diagnose issues and verify correct behavior.

Common CFDP states include:

### **Active**
The transaction is currently in progress. Data is being sent, and PDUs are being exchanged.

### **Completed**
The file has been delivered successfully.  
For Class 2 transfers, this means the destination acknowledged receipt.

### **Failed**
The transaction encountered an error.  
Possible causes include:
* Missing or unreachable destination node  
* Corrupted PDUs  
* Timeout or link interruption  
* Incorrect configuration in ION  

### **Suspended**
The transaction has been paused, either manually or due to a network condition.  
It may resume automatically depending on configuration.

### **Cancelled**
The transaction was terminated before completion.  
This may occur due to user action or protocol-level cancellation.

### **Acknowledged / Finished**
For Class 2 transfers, this indicates that the destination has confirmed receipt and the transaction is fully closed.

These states may appear differently depending on the GUI version, but the underlying CFDP meanings remain the same.

---

## Troubleshooting
<!-- Common issues and solutions -->

This section lists common issues encountered when running SpaceZilla and their possible solutions.

### **The GUI does not launch**
Possible causes:
* PySide6 not installed  
* Python environment not activated  
* Missing dependencies  

Try:

python3 -c "import PySide6"  
python3 -c "import pyion"

### **Transfers fail immediately**
Possible causes:
* Incorrect destination entity ID  
* ION not running  
* Missing configuration files  
* Incorrect file paths  

Verify that:

ionstart -I <config-file>

is running on both nodes.

### **Transfers stall or never complete**
Possible causes:
* Network interruption  
* Misconfigured ION timers  
* Missing acknowledgments (Class 2)  

Check the log viewer for:
* NACKs  
* Timeouts  
* Missing PDUs  

### **pyion cannot find ION libraries**
Ensure that:
* `ION_HOME` is set correctly  
* `LD_LIBRARY_PATH` is not overriding system paths  
* ION was installed using `sudo make install`  

### **Docker version behaves differently**
If using Docker:
* Ensure the entrypoint branch is checked out  
* Ensure Docker permissions are configured  
* See the Docker section in the Getting started page  

---

This page provides the basic workflow for using SpaceZilla.  
For configuration details, see the [[Configuration]] page.  
For architectural information, see the [[Architecture and design]] page.
For developer‑level architecture, startup flow, and environment setup, see the [[Development guide]] page.
