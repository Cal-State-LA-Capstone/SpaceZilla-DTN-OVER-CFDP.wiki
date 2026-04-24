
This page describes the expectations, workflow, and guidelines for contributing to the SpaceZilla project. It is intended for all team members and provides a high‑level overview of how to contribute effectively. 

For detailed DevOps workflow, CI/CD behavior, and GitOps practices, see the [[DevOps and GitOps Workflow]] page. 
 
For developer environment setup, architecture, and testing instructions, see the [[Development guide]].

For instructions on adding new GUI features, backend logic, IPC endpoints, or persistent data, see the [[Feature development guide]].


---

## Contents
* [How to contribute](#how-to-contribute)
* [Branching rules](#branching-rules)
* [Creating a feature branch](#creating-a-feature-branch)
* [Commit message guidelines](#commit-message-guidelines)
* [Pull request process](#pull-request-process)
* [Coding standards](#coding-standards)
* [Documentation standards](#documentation-standards)
* [Testing your changes](#testing-your-changes)
* [Where to get help](#where-to-get-help)

---

## How to contribute

All contributions must go through pull requests.  
No one commits directly to `main`.

General workflow:
1. Pull the latest `main`
2. Create a feature or fix branch
3. Make changes locally
4. Test your changes
5. Commit with clear messages
6. Push your branch
7. Open a pull request
8. Request review
9. Merge after approval

For CI/CD details, see the [[DevOps and GitOps Workflow]] page.

---

## Branching rules

SpaceZilla uses a structured branching strategy:

| Type | Pattern | Purpose |
|------|---------|---------|
| Feature | `feature/<team>-*` | New features |
| Fix | `fix/*` | Bug fixes |
| Docs | `docs/*` | Documentation updates |
| Hotfix | `hotfix/*` | Urgent fixes |

Examples:

feature/frontend-file-queue  
feature/backend-cfdp-put  
fix/gui-freeze  
docs/update-user-guide  


---

## Creating a feature branch

Always branch from the latest `main`:

git checkout main  
git pull origin main  
git checkout -b feature/frontend-new-panel  

Keep branches focused on a single feature or fix.

---

## Commit message guidelines

Use clear, descriptive commit messages.

Recommended format:

```
<type>: <short description>
```

Examples:

feat: add CFDP progress bar  
fix: correct pyion import path  
docs: update Getting started with Docker section  


Avoid vague messages like “updates” or “fix stuff”.

---

## Pull request process

Before opening a PR:
* Ensure your branch is up to date with `main`
* Run tests locally
* Confirm the application launches without errors

A good PR includes:
* What changed
* Why it changed
* How it was tested
* Screenshots (for UI changes)

PRs require:
* At least one approval  
* All CI checks passing  

For CI behavior, see [[DevOps and GitOps Workflow]].

---

## Coding standards

### Python
* Follow PEP 8
* Use descriptive names
* Keep functions small
* Add docstrings and comments where needed

### GUI (PySide6)
* Separate UI logic from backend logic
* Avoid heavy logic inside button callbacks
* Use signals/slots appropriately

### Backend (pyion / ION)
* Wrap pyion calls in helper functions
* Log errors clearly
* Avoid duplicating ION configuration logic

---

## Documentation standards

SpaceZilla uses a consistent wiki style:
* Sentence case for headings
* `##` for all section headers
* Short lead‑in sentences before code blocks
* Cross‑link to other pages when helpful
* Keep pages focused on one topic

Update documentation whenever:
* A feature is added
* Behavior changes
* Setup instructions change

---

## Testing your changes

Before submitting a PR:

### Manual installation workflow
Use this if working with:
* ION
* pyion
* CFDP internals

Test by:
* Running `ionstart`
* Sending a file through the GUI
* Checking logs and CFDP states

### Docker workflow
Use this for:
* GUI changes
* Python logic
* Entry‑point behavior

Run:

uv run main.py

---

## Where to get help

If you get stuck:
* Check the wiki pages (Getting started, User guide, Configuration)
* Review the [[DevOps and GitOps Workflow]] page
* Share error messages or screenshots

Everyone is encouraged to ask questions as this project has many moving parts.

---