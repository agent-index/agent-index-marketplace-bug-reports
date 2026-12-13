---
name: my-bugs-setup
type: setup
version: 1.0.1
collection: bug-reports
description: Setup for the my-bugs skill — no member-specific configuration; all config is org-mandated at collection install time.
target: my-bugs
target_type: skill
upgrade_compatible: true
---

## Setup Overview

My Bugs requires no member-specific configuration. It uses the org-mandated `bug_log_path` from the collection setup. This setup validates install and filesystem access only.

---

## Pre-Setup Checks

- Collection setup completed (verify `collection-setup-responses.md` exists at `/bug-reports/setup/collection-setup-responses.md`, by plain path on every backend) → if not: "Your org admin needs to complete the bug-reports collection setup first."
- Remote filesystem accessible (`aifs_auth_status()`) → if not: "Please check your remote filesystem connection or run '@ai:member-bootstrap'."
- Member write access to `bugs/` has been provisioned by the admin (collaborative-acls.json applied via `@ai:install-collection bug-reports`); my-bugs only writes a reply into the member's own bug file.

---

## Parameters

No member-defined parameters. All configuration is inherited from the collection setup.

---

## Setup Completion

1. Validate remote filesystem access.
2. Register entry in `member-index.json` with alias `@ai:my-bugs`.
3. Confirm to member: "My Bugs is ready. Say 'show my bugs' to see what happened to bugs you reported."

---

## Upgrade Behavior

### Preserved Responses
- None (no member-specific parameters)

### Reset on Upgrade
- None

### Requires Member Attention
- None

### Migration Notes
- v1.0.0: initial release (bug-reports 1.5.0).
