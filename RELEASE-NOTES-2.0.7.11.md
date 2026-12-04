# NetConverter.local 2.0.7.11 — Estate reports and selected firewall scope

FMC full Excel exports now include domain/device inventory, native policies and rules, object catalogs, interfaces, routes, assignments, VPN and capture evidence. The Summary uses captured interface and access/NAT rule counts. FMC estate views offer the full workbook and an estate overview PDF; selected-device reports remain scoped to their snapshot.

Check Point and FortiManager full Excel exports retain additional object, network, VPN and coverage tables. Long cells use continuation columns instead of silent truncation. Catalog presence, no captured incoming reference and proven operational inactivity are distinct; a report never authorizes deletion or declares target-vendor equivalence.

FMC assessment resolves two documented policy-type aliases only with captured family and domain evidence. Conflicting domain metadata and multiple definitions remain unresolved. Native values are unchanged. New assessments use projection version 10; saved results remain historical and require rerunning for this correction.

Selected Check Point packages retain VPN communities only when captured gateway/member identity or a retained rule proves applicability. Relevant peer definitions survive. Unproven membership is recorded as a coverage gap; unrelated communities are excluded.

Panorama selected-firewall review accepts valid negation with an empty device/tag selection. No devices are excluded by that empty selection. Exports still narrow retained targets to the selected serial and VSYS. Malformed or unsupported selectors remain refused. Filename-only sibling identity is still unverified and does not authorize automatic merge or HA pairing.

## Verification boundary

Synthetic regression and exact-image checks, source preservation, export/reopen, upgrade/rollback and customer-capture review results are recorded in the release PR. Affected lanes are FMC, Panorama, Check Point and FortiManager. ASA, standalone Palo Alto and standalone FortiGate receive no new platform qualification from these fixes. No live firewall commit, native Windows, downloadable installer acceptance or production migration is claimed. Collectors and engine pins are unchanged.

Semantics references: [PAN-OS policy target documentation](https://docs.paloaltonetworks.com/ngfw/help/10-2/policies/policies-security/building-blocks-in-a-security-policy-rule) and [Palo Alto SDK policy reference](https://pan-os-python.readthedocs.io/en/stable/module-policies.html).
