This page describes the full development workflow used by the SpaceZilla team, including branching strategy, CI/CD pipelines, testing expectations, and team coordination. This page is intended for backend, frontend, and testing/DevOps teams.

For general contribution rules, see the [[Contributing guide]].

---

## Contents
* [Repository structure](#repository-structure)
* [Branching strategy](#branching-strategy)
* [Development workflow](#development-workflow)
* [CI/CD pipeline](#cicd-pipeline)
* [Dos and don'ts](#dos-and-donts)
* [Common git commands](#common-git-commands)
* [Team coordination scenarios](#team-coordination-scenarios)
* [Testing expectations](#testing-expectations)
* [Code review guidelines](#code-review-guidelines)
* [Runtime logger integration](#runtime-logger-integration)
* [FAQ](#faq)
* [Additional resources](#additional-resources)

---

## Repository structure

```text
SpaceZilla-DTN-OVER-CFDP/
├── backend/
│   ├── __init__.py          — Docker container management (build, start, stop)
│   ├── fileQueue.py         — CFDP file transfer queue (FileQueue class)
│   └── test_backend.py      — Legacy test harness
├── controller.py            — Central orchestrator (boot, shutdown, spawn_peer)
├── docker/
│   └── pyion_v414a2.dockerfile  — ION + pyion Docker image
├── docs/
│   ├── CONTRIBUTING.md      — Developer guide for adding features
│   └── SDDandSRD.md
├── frontend/
│   ├── __init__.py          — GUI layer (show_node_picker, show_main_window, teardown)
│   ├── node_picker.py       — Node Picker dialog logic
│   ├── NodePickerDialog.ui  — Node Picker Qt Designer file
│   ├── SpaceZilla_ver0/     — Main window UI files and logic
│   │   ├── spacezilla_main.py
│   │   ├── ui_spacezilla.py     — Auto-generated (do not hand-edit)
│   │   ├── SpaceZilla_ver0.ui
│   │   └── ... (dialog .ui files)
│   └── test_frontend.py     — Legacy test harness
├── main.py                  — Entry point (thin launcher)
├── runtime_logger/
│   ├── __init__.py          — Exports: setup_logging, get_logger
│   └── logger.py            — Rotating file + console logging
├── store/                   — On-disk data layer (JSON files)
│   ├── __init__.py          — Re-exports from submodules
│   ├── models.py            — Dataclasses (NodeMeta, NodeConfig, NodeState, etc.)
│   ├── paths.py             — OS-correct path helpers via platformdirs
│   ├── nodes.py             — Per-node CRUD operations
│   ├── globals.py           — App-wide settings and themes
│   └── rc_fields.py         — ionstart.rc form field definitions
├── tests/
│   ├── conftest.py          — Shared fixtures (temp dir for store)
│   ├── test_store.py        — A/B tests for the store package
│   └── test_node_picker.py  — Docker check stub tests
├── pyproject.toml
└── uv.lock
```

---

## Branching strategy

`main` cannot be committed to directly. All changes must go through Pull Requests.

Branch naming conventions:

| Team | Pattern | Example |
|------|---------|---------|
| Backend | `feature/backend-*` | `feature/backend-cfdp-put` |
| Frontend | `feature/frontend-*` | `feature/frontend-queue-ui` |
| Testing | `feature/testing-*` | `feature/testing-runtime-logs` |
| Hotfix | `hotfix/*` | `hotfix/connection-crash` |
| Docs | `docs/*` | `docs/update-readme` |

---

## Development workflow

1. Create a branch  
2. Code & commit  
3. Push and open PR  
4. CI runs automatically  
5. Review & merge  

Example:

git checkout main  
git pull  
git checkout -b feature/backend-cfdp-put  


---

## CI/CD pipeline

Pipeline stages:

```text
Developer Pushes Code
         ↓
GitHub PR Created
         ↓
Automated Checks (PR Level)
  ├── Linting
  ├── Unit Tests
  ├── Security Scan
  └── Build Validation
         ↓
Code Review by Team
  └── ≥1 Approval Required
         ↓
Merge to Main
  └── Feature Branch Deleted
         ↓
Integration Tests (Main Branch)
  ├── Full Test Suite
  ├── Integration Tests
  └── E2E Tests on Testbed
         ↓
Deploy to Testbed (Automatic)
  └── Runtime Logger Captures Events 
```

---

## Dos and don'ts

###  DO
- Pull from `main` before branching  
- Write clear commit messages  
- Run tests locally  
- Keep PRs small  
- Update documentation  

###  DON'T
- Commit to `main`  
- Force push  
- Ignore CI failures  
- Leave PRs stale  
- Commit secrets  

---

## Common git commands

### Starting a new feature
```bash
# Get latest code from main
git checkout main
git pull origin main

# Create and switch to new branch
git checkout -b feature/your-feature-name

# Example for backend team:
git checkout -b feature/backend-file-transfer

# Example for frontend team:
git checkout -b feature/frontend-queue-display
```

### Saving your work
```bash
# Check what files changed
git status

# Stage all changes for commit
git add .

# Or stage specific files
git add backend/cfdp_interface/put_operation.py

# Commit with descriptive message
git commit -m "Add CFDP PUT operation wrapper"

# Push to GitHub
git push origin feature/your-feature-name
```

### Updating your branch with latest main
```bash
# Someone merged to main while you were working
# Update your branch to include their changes

git checkout main
git pull origin main
git checkout feature/your-feature-name
git merge main

# If there are conflicts, Git will tell you which files
# Edit those files, resolve conflicts, then:
git add .
git commit -m "Merge latest main into feature branch"
git push origin feature/your-feature-name
```

### Checking PR status
```bash
# See all branches
git branch -a

# See what commits are in your branch but not main
git log main..HEAD

# See what changed in your branch
git diff main
```

### Making a mistake
```bash
# Undo last commit but keep changes
git reset --soft HEAD~1

# Discard ALL local changes (CAREFUL - This cannot be undone)
git checkout .

# Abandon branch and start over
git checkout main
git branch -D feature/bad-branch-name
git checkout -b feature/good-branch-name
```

---

## Team coordination scenarios

Includes:
- Backend → Frontend handoff  
- Frontend requesting backend changes  
- Breaking changes  
- Merge conflict resolution  

### Scenario 1: Backend Adds New Function

1. Backend creates `feature/backend-file-listing` branch
2. Backend implements function + writes tests
3. Backend creates PR with description
4. Testing team reviews for testability
5. Backend addresses review comments
6. PR approved and merged to `main`
7. **Frontend pulls latest `main` to use new function**

```bash
# Frontend developer updates their code
git checkout main
git pull origin main
# Now you have the new backend function!
```

### Scenario 2: Frontend Needs Backend Change

1. Frontend creates **GitHub Issue** describing the need
2. Teams discuss in issue comments or Slack
3. Backend implements the requested change
4. Backend creates PR
5. Both teams test integration together on testbed
6. Merge when both teams confirm it works

### Scenario 3: Breaking Change (Function Signature Changes)

**Option A - Coordinate in Same PR:**
```
Backend creates PR with BOTH:
  ├── Backend changes
  └── Frontend updates to match
      
Single atomic commit = no broken builds!
```

**Option B - Two PRs:**
```
1. Backend deprecates old function, adds new one
2. Frontend updates to use new function
3. Backend removes old function in separate PR
```

### Scenario 4: Merge Conflicts

**Don't Panic!** Merge conflicts are normal.

```bash
# You'll see something like this:
Auto-merging backend/cfdp_interface/transfer.py
CONFLICT (content): Merge conflict in backend/cfdp_interface/transfer.py
Automatic merge failed; fix conflicts and then commit the result.
```

**Resolution:**
1. Open the conflicting file
2. Look for conflict markers:
```python
<<<<<<< HEAD
# Your changes
def transfer_file(source, dest):
    return cfdp.put(source, dest)
=======
# Their changes  
def transfer_file(source, destination, entity_id):
    return cfdp.put(source, destination, entity_id)
>>>>>>> main
```
3. Decide which code to keep (or combine both)
4. Remove conflict markers
5. Save, stage, commit:
```bash
git add backend/cfdp_interface/transfer.py
git commit -m "Resolve merge conflict in transfer function"
git push
```

---

## Testing expectations

### Backend Team
**Before creating PR:**
-  Write unit tests for your function
-  Run `pytest backend/tests/`
-  Run `pylint backend/` (code style)
-  Test manually with ION testbed if possible

**In PR description:**
- Describe how you tested
- Include any ION configuration needed
- Note any dependencies on other functions

### Frontend Team
**Before creating PR:**
-  Test UI manually - does it work?
-  Test with actual backend functions (not mocked)
-  Check different screen sizes if applicable
-  Run any frontend tests

**In PR description:**
- Include screenshots/video if UI changed
- Describe user interaction flow
- Note any backend functions you're calling

### Testing/DevOps Team
- Review all PRs for testability
- Maintain CI/CD pipeline
- Add integration/E2E tests as features develop
- Monitor testbed health
- Keep Runtime Logger functional

---

## Code review guidelines

Reviewers check:
- Correctness  
- Readability  
- Test coverage  
- Documentation updates  

Authors should:
- Respond to comments  
- Make requested changes  
- Re‑request review  

---

## Runtime logger integration

The Runtime Logger is **shared by all teams** and lives in `runtime_logger/` directory.

### How to Use in Your Code

```python
from runtime_logger import log

# In backend code:
[log.info](http://log.info/)("CFDP transfer started", entity_id=42, file="data.bin")
log.error("Connection timeout", endpoint="ipn:2.1")
log.debug("Received chunk", size=1024, sequence=5)

# In frontend code:
[log.info](http://log.info/)("User initiated file transfer", source="/path/to/file")
log.warning("Queue is full", pending_transfers=10)

# In test code:
log.debug("Test starting", test_name="test_cfdp_put")
[log.info](http://log.info/)("Test completed", duration="2.3s", status="PASSED")
```
---

## FAQ

### Q: CI is failing, what do I do?
**A:** Check your PR to see error details. Common fixes:
- Linting errors: Run `pylint` locally and fix style issues
- Test failures: Run `pytest` locally to reproduce
- Security scan: Update dependencies or fix flagged code

### Q: How do I test locally before pushing?
**A:** 
```bash
# Run tests
pytest

# Check code style
pylint backend/  # or frontend/

# Check for common security issues
safety check
```

### Q: Can I work on multiple features at once?
**A:** Yes! Create separate branches for each:
```bash
git checkout -b feature/backend-feature1
# work on feature 1...

git checkout main
git checkout -b feature/backend-feature2
# work on feature 2...

# Switch between them:
git checkout feature/backend-feature1
git checkout feature/backend-feature2
```

### Q: My branch is behind main and has conflicts?
**A:** Update your branch:
```bash
git checkout main
git pull origin main
git checkout feature/your-branch
git merge main
# Resolve conflicts if any
git push
```

### Q: Who reviews my PR?
**A:** 
- Tag your team lead or someone familiar with the code
- Testing team reviews all PRs for testability
- Anyone on the team can review!

### Q: How long should I wait for review?
**A:** 
- Give reviewers 24-48 hours
- If urgent, message in Slack
- If no response after 2 days, ping reviewer directly

### Q: I accidentally committed to main locally!
**A:**
```bash
# Don't panic! You can't push to main anyway
# Reset your local main to match remote
git checkout main
git reset --hard origin/main

# Your changes aren't lost, they're just uncommitted
# Create a proper feature branch:
git checkout -b feature/my-changes
git add .
git commit -m "My changes"
```

### Q: I need to undo my last push
**A:**
```bash
# If you haven't created PR yet:
git reset --hard HEAD~1  # Undo last commit locally
git push --force origin feature/your-branch

# If PR is already created:
# Better to create a new commit that fixes it
git revert HEAD
git push origin feature/your-branch
```

---

## Additional resources

The following links provide background information and official documentation relevant to DevOps, CI/CD, and distributed‑system development.  
These links are included here for convenience and are also listed on the **References** page.

### Git & GitHub
- https://git-scm.com/doc  
- https://docs.github.com/en/pull-requests  
- https://docs.github.com/en/actions  

### Python tooling
- https://docs.pytest.org/  
- https://pylint.readthedocs.io/  
- https://astral.sh/uv  

### ION & CFDP
- https://ion-dtn.readthedocs.io/  
- https://cwe.ccsds.org/sls/docs/CFDP  

### DevOps practices
- https://12factor.net/  
- https://martinfowler.com/articles/continuousIntegration.html  

---

## Next steps

After reviewing the DevOps workflow, you may want to continue with:

* [[Contributing guide]] — expectations for contributors, PR rules, and collaboration norms  
* [[Development guide]] — how to build, run, and develop SpaceZilla locally  
* [[Testbed]] — how integration and E2E tests run on the distributed environment 
* [[Feature Development Guide]] - instructions on adding new features to SpaceZilla 

These pages provide the information needed to contribute effectively, understand the system architecture, and participate in the CI/CD pipeline.

---

## Maintainers

This page is maintained by the **Testing/DevOps Team**.  
Team members are encouraged to update this page as workflows evolve, CI/CD pipelines expand, or new tools are adopted.

For questions, suggestions, or improvements, open a GitHub Discussion.

---
