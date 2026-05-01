The backend layer handles all communication between the controller and the Docker container running ION. It manages the container’s lifecycle and converts controller commands into HTTP requests sent to `ion_server.py` inside the container. The backend also manages the file transfer queue with background threading and uses a facade so that the controller never has to deal with HTTP or Docker directly.

---

## Contents
* [Overview](#overview)
* [Pyion Wrappers](#pyion-wrappers)
* [CFDP Operations](#cfdp-operations)
* [Event Handling](#event-handling)
* [Logging](#logging)
* [Next steps](#next-steps)

---

## Overview
The backend layer handles all of the communication between the controller and the Docker container running ION. It manages the container’s life cycle, and it turns the commands from the controller into HTTP requests to `ion_server.py` inside the container. The backend also manages the file transfer queue with background threading, and uses a facade so that the controller never has to deal with HTTP or Docker directly.

---

## Pyion Wrappers
In the backend directory we have the `pyion_adapter.py` and it’s an HTTP client that talks to `ion_server.py` which is running inside the docker container. These two files help connect the pyion wrappers through HTTP so that the container can use the pyion wrappers. The pyion_adapter sends the HTTP request to the container’s exposed port.

Endpoints:

- **POST /connect** — tells ion_server to open a BP endpoint and CFDP entity  
- **POST /disconnect** — tears down the connection inside the container  
- **GET /connected** — checks if ion_server has an active CFDP entity  
- **POST /send_file** — tells ion_server to call `cfdp_send`  
- **POST /wait_for_transaction_end** — blocks until the transfer completes inside the container  
- **POST /apply_contact_plan** — sends an RC update to ion_server to add a new peer (receiver)  
- **POST /connect_cfdp** — switches the active CFDP entity to a new peer (receiver)

---

## CFDP Operations
In the backend directory there is a file named `transfer_backend.py` that handles the file queue using threading locks to prevent race conditions. When we call `send_files()` it spawns a background thread that loops through queued files. Each iteration calls `adapter.send_files()` then it calls `adapter.wait_for_transaction_end()` with a timeout.

Each file is tracked using a queue ID and its status changes depending on the current state. For example, it starts at **Queued**, then it changes to **Running** when it’s being sent, and then it changes to **Completed** or **Failed** depending on whether or not the file sent.

We also use `apply_contact_plan()` and `connect_cfdp()` which use the adapter for switching receivers dynamically.

---

## Event Handling
Since pyion runs inside the container, CFDP events are handled by `ion_server.py` internally meaning that the host side does not register event handlers directly. The `TransferBackend` class transfers the result using `wait_for_transaction_end()`. The file status updates are tracked in the queue dictionary and pushed to the UI using the `status_change_callback` that the IPC server registers when it calls `send_files()`.

---

## Logging
The backend uses `runtime_logger` throughout the project. It tells us the container lifecycle, events like the build, start, and stop. `transfer_backend.py` uses `[DEBUG]` to signify potential bug errors in the queue events, send results, and transactions. We also have the `ionlog_parser`, however this does not work yet, so it can be ignored.

---


## Next steps

After reviewing the Backend page, you may want to continue with:

* [[Feature development guide]] — adding new backend logic, IPC endpoints, or CFDP features  
* [[Development guide]] — understanding the full startup and container lifecycle  
* [[Architecture and design]] — how the backend interacts with the Controller and container  

These pages provide the context needed to extend and maintain the backend effectively.

