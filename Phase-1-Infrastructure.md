<sub>PROJECT PLAN · PHASE 1 OF 9 · 30 Nov – 4 Dec · LINUX · ANSIBLE</sub>

# Phase 1 · Infrastructure

> [!NOTE]
> **Goal:** Every server exists, is reachable, hardened and identical — built by Ansible, never by hand.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p1-dark.svg">
  <img src="images/roadmap-p1.svg" alt="Phase 1 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| No servers, or servers nobody can log into. | ✅ A table of every VM (IP, CPU, RAM, disk, OS)<br>✅ All 3 people can SSH to every VM with keys only<br>✅ `common.yml`: users, SSH hardening, firewall, time sync, Docker |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#2](https://github.com/Muhamed404/retail-store/issues/2) | Inventory servers/VMs and access | B · Infra | 0.5 day | — |
| [#10](https://github.com/Muhamed404/retail-store/issues/10) | Ansible role: common (base hardening) | B · Infra | 1–2 days | #2 |

Each issue has the full steps, files and check commands.

## In what order
#2 first (we need the list of machines), then #10 on all of them.

## The phase is done when you can show this
- [ ] `ansible all -m ping` → all green
- [ ] Run the playbook twice → second run says `changed=0`
- [ ] Password SSH to any VM is refused

Show it to the whole team, then close the milestone.

## What you will learn
Linux administration, SSH keys, firewalls, Ansible roles and idempotency.

---

| [[← Phase 0|Phase-0-Setup]] | [[The plan|The-Plan]] | [[Phase 2 →|Phase-2-Docker]] |
|:---|:---:|---:|
