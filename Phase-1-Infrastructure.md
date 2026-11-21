<sub>PROJECT PLAN · PHASE 1 OF 9 · 30 Nov – 4 Dec · LINUX · ANSIBLE</sub>

# Phase 1 · Infrastructure

> [!NOTE]
> **Goal:** Every server exists, is reachable by name and from anywhere over Tailscale, hardened and identical — built by Ansible, never by hand.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p1-dark.svg">
  <img src="images/roadmap-p1.svg" alt="Phase 1 in the roadmap" width="100%">
</picture>

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#2](https://github.com/Muhamed404/retail-store/issues/2) | Inventory servers/VMs and access | B · Infra | 0.5 day | — |
| [#10](https://github.com/Muhamed404/retail-store/issues/10) | Ansible role: common (base hardening) | B · Infra | 1–2 days | #2 |
| [#53](https://github.com/Muhamed404/retail-store/issues/53) | DNS server: BIND9 on dns-01 for retail.internal | B · Infra | 1 day | #2 #10 |
| [#54](https://github.com/Muhamed404/retail-store/issues/54) | Remote access: Tailscale subnet router on vpn-01 | B · Infra | 0.5 day | #2 #10 #53 |

Each issue has the full steps, files and check commands.

## In what order
#2 first (the list of machines), then #10 on all of them, then #53 on `dns-01`, then #54 on `vpn-01`. After #53, re-run `common.yml` so every server uses our DNS.

## The phase is done when you can show this
- [ ] `ansible all -m ping` → all green
- [ ] Run the playbook twice → second run says `changed=0`
- [ ] Password SSH to any VM is refused
- [ ] `dig harbor.retail.internal` and `dig x.stg.retail.internal` answer from every server
- [ ] From outside the home network, each team member reaches the ESXi UI and every VM over Tailscale

Show it to the whole team, then close the milestone.

---

| [[← Phase 0|Phase-0-Setup]] | [[The plan|The-Plan]] | [[Phase 2 →|Phase-2-Docker]] |
|:---|:---:|---:|
