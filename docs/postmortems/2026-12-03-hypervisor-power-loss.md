# Postmortem: hypervisor power loss x2, OpenBao sealed ~22h

- Date: 2026-12-03
- Severity: **Medium** (whole lab down twice in one day; no observed data loss, but abrupt
  stops with no UPS put data at risk; the secret-sync pipeline was stalled for ~22h)
- Status: **Resolved 2026-12-04 ~11:30 CST.** Follow-ups in Action items
- Duration: host down 10:39:45–10:51 and 13:08:14–13:30 CST; ESO pipeline stalled from
  13:30 until the 2026-12-04 unseal (~22h)
- Author: homelab-platform
- Drill: no — unplanned

## Summary

The Proxmox host (Dell R730xd) stopped abruptly twice on 2026-12-03 (logs end 10:39:45
and 13:08:14 CST; no panic, no shutdown), auto-powered back on both times (restore policy
"previous", back at 10:51 and 13:30). Likely mains power cuts/brownouts, but unproven:
the iDRAC SEL has recorded nothing since 2026-06-26 (entry 1, "Event Logging Disabled").
Because OpenBao uses manual unseal (ADR 0014), it came back sealed after the 13:30 boot
and stayed sealed ~22h. All 13 SecretStores went InvalidProviderConfig and all 20
ExternalSecrets went not-Ready, while running pods stayed unaffected (the synced k8s
Secrets persist). The ADR 0014 assumption "sealed is an outage the owner must notice"
held mechanically but failed operationally: of the 20 ExternalSecrets only
dev/belleshop-db-eso had an alert, so nothing said the whole fleet was stalled. Separately,
03:37–03:51 CST saw a ~10 min internet loss (public probes + Alertmanager webhook failed,
then resolved; the host stayed up).

## Timeline (America/Chicago, CST)

| When | What |
|---|---|
| 2026-12-03 03:37–03:51 | Separate: ~10 min internet loss; public probes + Alertmanager webhook failed, then resolved; host stayed up |
| 2026-12-03 10:39:45 | First abrupt stop — host logs end, no panic, no shutdown |
| 2026-12-03 10:51 | Host back (auto power-on, policy "previous") |
| 2026-12-03 13:08:14 | Second abrupt stop — logs end again |
| 2026-12-03 13:30 | Host back; OpenBao starts SEALED (manual unseal, ADR 0014) |
| 2026-12-03 13:30 → | All 13 SecretStores InvalidProviderConfig; all 20 ExternalSecrets not-Ready; running pods unaffected. **Detect:** only dev/belleshop-db-eso had an alert — nothing paged about the other 19 secrets or the 13 stores |
| 2026-12-04 ~11:30 | OpenBao unsealed (~22h after the 13:30 boot) |
| 2026-12-04 ~11:30+ | **Mitigate/Recover:** bulk force-sync annotation on every ExternalSecret; all recovered within ~1 min; SecretStores Valid again |

## Root causes

1. **Abrupt host power loss with no UPS and no hardware evidence.** The host lost power
   twice in one day (third/fourth event since 2026-11-28); with no UPS there is no
   ride-through and no clean shutdown, and with iDRAC event logging disabled since
   2026-06-26 there is no SEL record to distinguish mains cuts from PSU faults.
2. **Detection gap around the sealed window.** OpenBao is sealed by design after every
   restart, but the alerting covered only one ExternalSecret (belleshop-db-eso); no
   generic ExternalSecret/SecretStore alert existed, and the hypervisor has no node
   exporter, so no host-level "the host restarted, go unseal" signal existed either.
3. **Recovery was fast but undocumented.** The bulk force-sync one-liner recovered all
   20 ExternalSecrets within ~1 min once the store was unsealed — the knowledge existed,
   but not in a runbook checklist attached to a restart.

## What worked

- Auto power-on (policy "previous") brought the host back both times, no operator action.
- Running pods were completely unaffected: the synced k8s Secrets persist while the
  store is sealed, exactly as designed.
- `BelleShopDbEsoSyncFailed` fired — the one alert that existed did its job.
- The 03:37–03:51 internet loss self-resolved with the host up; public probes and the
  Alertmanager webhook recovered on their own.

## What went badly

- 12 SecretStores' and 19 ExternalSecrets' failure was invisible (only
  belleshop-db-eso alerted); OpenBao sat sealed ~22h because nothing told the owner to
  act, while most ExternalSecrets' 1h refreshInterval kept failing against an
  InvalidProviderConfig store.
- No hardware evidence for the root failure: iDRAC SEL logging has been disabled since
  2026-06-26 ("Event Logging Disabled"), so "mains cut" remains a hypothesis.
- The host's own email never arrives at all: postfix tries direct port-25 delivery to
  Gmail, which the ISP blocks — host mail has been queueing, never delivered, so the
  host could never have paged anyone by mail either.
- No UPS: two abrupt power cuts in one day on a host running every lab VM is a direct
  filesystem/data-integrity risk (no corruption observed this time).

## Action items

- [ ] Ship `ExternalSecretNotReady` + `SecretStoreNotValid` with promtool tests
  (`eso-general-rules`, this PR) so any secret/store failure pages, not just belleshop's.
- [ ] Ship `LabHypervisorRestarted` with a promtool test (this PR): three-plus k8s nodes
  booted within 15 minutes means the host came back — go unseal OpenBao.
- [ ] Owner: re-enable iDRAC SEL/Lifecycle logging and set iDRAC NTP + timezone
      ([idrac-and-firewall.md](../runbooks/idrac-and-firewall.md), section 1a).
- [ ] Owner: add an authenticated SMTP notification target in the PVE UI so host
      notifications stop depending on blocked port 25
      ([proxmox.md](../runbooks/proxmox.md), section 4).
- [ ] Owner: UPS + NUT clean shutdown, two PSUs on separate circuits
      ([proxmox.md](../runbooks/proxmox.md), section 5).
- [ ] Consider a node exporter on the hypervisor itself — it has none today;
      `LabHypervisorRestarted` infers host restarts from the VM boots instead.
- [ ] After any host restart: unseal → bulk force-sync → confirm SecretStores Valid
      (now a checklist: [openbao.md](../runbooks/openbao.md), section 3a).

## Lessons

1. **A sealed secret store is a fleet-wide outage.** Per-resource alerts on one
   ExternalSecret cannot represent 20 failing ones; the generic "anything is not
   syncing" alert is what turns a silent 22h stall into a 5-minute page.
2. **Auto power-on without auto unseal brings the lab back half-up.** A restart detector
   that names the manual step (unseal OpenBao, then force-sync) is actionable; one that
   just says "host restarted" is trivia.
3. **Hardware evidence decays silently.** Event logging disabled since June meant the
   December power losses left no record at all — verify the recorder works before the
   night you need it.
