# NetConverter.local 2.0.7.12 — Native VPN membership and FMC estate resilience

Check Point selected-device packages now recognize native `participant-gateways` and `member-gateways` alongside the existing VPN membership fields. Applicable community bodies and peer references are preserved. Communities belonging only to another gateway remain excluded, and unproven applicability remains an explicit coverage gap.

An invalid FMC access or NAT rule capture no longer prevents the entire estate from opening or exporting. The affected policy is marked invalid and excluded from rule counts with a warning; healthy devices and policies remain available. Selecting a device whose policy capture is invalid still fails validation. Source files are unchanged.

This revision includes the estate Excel/PDF, selected-firewall scope and assessment improvements documented in [2.0.7.11](RELEASE-NOTES-2.0.7.11.md). It introduces no additional report scope or platform acceptance.

## Verification boundary

Focused verification uses synthetic captures, source-byte preservation checks, selected-device refusals, report generation and the isolated candidate runtime. Release evidence is recorded in the follow-up PR. These two corrections affect Check Point and FMC; they do not add acceptance for ASA, standalone Palo Alto, Panorama, FortiManager or standalone FortiGate. No live firewall commit, native Windows acceptance, downloadable installer approval or production migration is claimed. Collectors and engine pins are unchanged.
