# EC2 Access via SSM (No Internet-Exposed SSH/RDP)

## Problem Statement

Developers and testers sometimes need temporary EC2 instances for debugging, validation, or feature testing.

A common anti-pattern is opening inbound SSH (`22`) or RDP (`3389`) to the internet (or to specific public IPs) for remote access. Security teams typically require a safer access path: **AWS Systems Manager (SSM) Session Manager**.

In practice, many engineers are blocked because they are unsure about:
- required AWS-side setup (IAM role/profile, SSM prerequisites)
- local machine prerequisites (CLI + Session Manager plugin)
- secure launch/connect/shutdown steps for Linux and Windows

This skill addresses that gap with a repeatable, security-first workflow.

---

## How the Skill Solves It

The skill provides a guided runbook to:
1. **Launch** a temporary EC2 instance with secure defaults.
2. **Connect** using SSM Session Manager (shell or RDP port-forwarding for Windows) without opening internet-facing admin ports.
3. **Shut down / clean up** resources safely.

It standardizes prompts, validations, and outputs so developers/testers can execute the workflow consistently.

---

## Security-First Design

The skill enforces these guardrails:
- No inbound internet SSH/RDP rules as part of normal workflow.
- SSM-first connectivity model.
- Explicit prerequisite checks before connect attempts.
- Clear lifecycle handling (launch, connect, terminate/cleanup).
- Tagging and cleanup guidance for temporary resources.

> Note: This README is intentionally generic and excludes organization-specific identifiers or sensitive environment details.

---

## Typical Use Cases

- Developer needs a short-lived Linux host for troubleshooting.
- Tester needs a Windows host for validation through secure remote access.
- Team wants a repeatable and auditable access pattern that aligns with security policies.

---

## What the Skill Covers

- Mandatory onboarding questions (action, OS, instance type, networking, key pair mode, etc.)
- Prerequisite checks (AWS + local machine)
- Launch workflow (Linux/Windows)
- Connect workflow:
  - Linux shell via SSM
  - Windows access via SSM-based RDP port forwarding
- Shutdown and cleanup workflow
- Troubleshooting guidance for common SSM and connectivity issues

---

## Inputs (Generic)

The skill expects user confirmation for key launch/connect parameters such as:
- target region
- action (`launch`, `connect`, `shutdown`)
- OS type (`linux`, `windows`)
- instance type
- VPC/subnet selection (or discovery)
- key pair mode (`create_new` / `use_existing`) when needed
- instance naming/ownership tags

---

## Outcome

Using this skill, teams can:
- reduce insecure ad-hoc access patterns,
- improve onboarding speed for dev/test environments,
- and maintain consistent, policy-aligned EC2 access workflows with SSM.

---

## Files in This Skill Folder

- `SKILL.md` — full operational skill instructions
- `EVAL-2026-03-07.md` — evaluation and iteration notes
- `README.md` — high-level problem/solution overview (this file)
