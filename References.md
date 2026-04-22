
This page collects all external and internal references used throughout the SpaceZilla project. It serves as a central library for documentation, standards, tools, and resources that support development, testing, DevOps, and user workflows.

All links on this page are also referenced throughout the wiki where relevant, but this page provides a complete, categorized list for convenience.

---

## Contents
* [Core technologies](#core-technologies)
* [ION & CFDP documentation](#ion--cfdp-documentation)
* [pyion documentation](#pyion-documentation)
* [Qt / PySide6 documentation](#qt--pyside6-documentation)
* [Docker & containerization](#docker--containerization)
* [Git, GitHub & DevOps](#git-github--devops)
* [Python tooling](#python-tooling)
* [SpaceZilla internal references](#spacezilla-internal-references)
* [Academic & standards references](#academic--standards-references)
* [Additional learning resources](#additional-learning-resources)

---

## Core technologies

These are the primary technologies used in SpaceZilla’s architecture.

### MBEDTLS
- https://github.com/Mbed-TLS/mbedtls  
- https://mbed-tls.readthedocs.io/

### Python
- https://docs.python.org/3/

### Linux / Ubuntu
- https://ubuntu.com/server/docs  
- https://manpages.ubuntu.com/

---

## ION & CFDP documentation

ION and CFDP form the backbone of SpaceZilla’s communication layer.

### ION-DTN
- ION documentation:  
  https://ion-dtn.readthedocs.io/en/ion-open-source-4.1.4-b.1/
- ION GitHub repository:  
  https://github.com/nasa-jpl/ION-DTN

### CFDP (CCSDS File Delivery Protocol)
- CCSDS 727.0-B-5 (CFDP Blue Book):  
  https://public.ccsds.org/Pubs/727x0b5.pdf
- CCSDS Space Link Services:  
  https://cwe.ccsds.org/sls/

### NASA DTN Resources
- NASA Delay/Disruption Tolerant Networking:  
  https://www.nasa.gov/general/dtn/

---

## pyion documentation

pyion is the Python interface used to interact with ION.

- pyion documentation (PDF):  
  https://app.readthedocs.org/projects/pyion/downloads/pdf/latest/
- pyion GitHub repository:  
  https://github.com/nasa-jpl/pyion

---

## Qt / PySide6 documentation

SpaceZilla’s GUI is built using PySide6 (Qt for Python).

- PySide6 Getting Started:  
  https://doc.qt.io/qtforpython-6/gettingstarted.html
- Qt Widgets documentation:  
  https://doc.qt.io/qt-6/qtwidgets-index.html
- Qt Designer:  
  https://doc.qt.io/qt-6/qtdesigner-manual.html

---


## Git, GitHub & DevOps

These references support the team’s GitOps workflow, CI/CD pipelines, and collaboration practices.

### Git
- Git documentation:  
  https://git-scm.com/doc
- Pro Git book (free):  
  https://git-scm.com/book/en/v2

### GitHub
- Pull requests:  
  https://docs.github.com/en/pull-requests
- GitHub Actions:  
  https://docs.github.com/en/actions
- GitHub Issues:  
  https://docs.github.com/en/issues

### DevOps practices
- Continuous Integration (Martin Fowler):  
  https://martinfowler.com/articles/continuousIntegration.html
- The Twelve-Factor App:  
  https://12factor.net/
- OWASP security guidelines:  
  https://owasp.org/www-project-top-ten/

---

## Python tooling

These tools are used across backend, frontend, and testing workflows.

### Testing & linting
- pytest:  
  https://docs.pytest.org/
- pylint:  
  https://pylint.readthedocs.io/

### Environment & dependency management
- uv (Astral):  
  https://astral.sh/uv

### Packaging
- pip documentation:  
  https://pip.pypa.io/en/stable/

---

## SpaceZilla internal references

These are internal documents and resources stored in the repository.

### Documentation
- SRS (Software Requirements Specification) — located in `docs/SRS.pdf`  
- SDD (Software Design Document) — located in `docs/SDD.pdf`

### Wiki pages
- [[Getting Started]]  
- [[User Guide]]  
- [[Configuration]]  
- [[Architecture and Design]]  
- [[Backend (pyion integration)]]  
- [[Frontend (PySide6 GUI)]]  
- [[Testbed]]  
- [[DevOps and GitOps Workflow]]  
- [[Contributing Guide]]  
- [[Development Guide]]
- [[Feature Development Guide]]

---

## Academic & standards references

These references support the theoretical and standards-based foundation of the project.

### CCSDS Standards
- CFDP Blue Book (727.0-B-5):  
  https://public.ccsds.org/Pubs/727x0b5.pdf
- Bundle Protocol (BPv7):  
  https://public.ccsds.org/Pubs/734x2b1.pdf

### Delay/Disruption Tolerant Networking (DTN)
- DTN Architecture RFC 4838:  
  https://datatracker.ietf.org/doc/html/rfc4838
- Bundle Protocol RFC 9171:  
  https://datatracker.ietf.org/doc/html/rfc9171

---

## Additional learning resources

These resources are optional but helpful for deeper understanding.

### Distributed systems
- MIT Distributed Systems Course Notes  
- Google SRE Book (free online):  
  https://sre.google/sre-book/table-of-contents/

### Python GUI development
- Qt for Python tutorials  
- Real Python PySide6 guides  

### DevOps & CI/CD
- GitHub Actions examples  
- Docker best practices  
- CI/CD patterns (Fowler, ThoughtWorks)

### Docker & containerization

Used for the future entrypoint workflow and testbed deployment.

- Docker Engine installation:  
  https://docs.docker.com/engine/install/
- Docker Compose:  
  https://docs.docker.com/compose/
- Dockerfile reference:  
  https://docs.docker.com/engine/reference/builder/


---

This page is maintained by the SpaceZilla team.  
Contributors are encouraged to add new references as the project evolves.
