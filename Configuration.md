## Configuration
This page explains the system requirements and environment expectations needed to run SpaceZilla successfully. These configurations ensure that all dependencies, containers, and UI components behave consistently across different platforms.

---

## Contents
* [Python & Dependencies](#python--dependencies)
* [Docker Requirements](#docker-requirements)
* [WSL Display Limitations](#wsl-display-limitations)
* [ION & PyION Handling](#ion--pyion-handling)
* [First‑Time Startup Duration](#first-time-startup-duration)
* [Related pages](#related-pages)
* [Next steps](#next-steps)

---

## Python & Dependencies

SpaceZilla requires **Python 3.13+**.

Before running the application for the first time, install all dependencies using:

```bash
uv sync
``` 
This ensures your environment matches the exact versions used during development.

## Docker Requirements
SpaceZilla uses Docker to run ION inside a containerized environment.

You must have:

- Docker Engine (Linux)

- Docker Desktop (Windows/macOS)

installed and running before launching SpaceZilla.

If Docker is not running, SpaceZilla will prompt you to start it.

## WSL Display Limitations
If you are running SpaceZilla inside WSL, some UI elements may not render correctly.

Specifically:

- Pause

- Cancel

- Resume

buttons may appear without their icon markings due to WSL’s limited Qt rendering support.

This does not affect functionality — only the visual appearance.

## ION & PyION Handling
Users do not need to install ION or PyION manually.

SpaceZilla handles all ION/PyION setup inside the Docker container, ensuring:

- Consistent behavior across machines

- No system‑level dependencies

- No manual configuration required

## First‑Time Startup Duration
When running SpaceZilla for the first time:

- Booting your first node may take 10–15 minutes  
  (Docker must build the container image)

After the initial build:

- Any future node creation or startup typically takes 30 seconds to 1 minute

This is normal and expected.

---
## Next steps
After reviewing the Configuration page, you may want to continue with:

- [[Getting started]] — how to install, launch, and run SpaceZilla

- [[Architecture and design]] — how the containerized node service works

- [[Development guide]] — how to build and develop SpaceZilla locally

These pages provide the context needed to understand how SpaceZilla initializes, configures its environment, and prepares the containerized ION node for operation.
