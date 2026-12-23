# NetConverter Local 2.0.7.19

NetConverter — by ValeronLabs LLC

This version makes Local produce the documents a Panorama clean-up or a move to
Strata Cloud Manager is scoped from: a configuration summary, the scope per
firewall pair, the policy each firewall receives, and the lists behind every
count, as text, Excel and PDF. It adds three checked clean-ups of a Panorama
working copy. Local still never writes to a Panorama or a firewall and never
changes the file you uploaded.

Local reports counts, findings and their basis. It does not state hours, days,
cost or price in any view, report or tool result: the day figures that the SCM
estimator showed in 2.0.7.16 to 2.0.7.18 are removed. Every report is in every
installation.

## Summary page for a Panorama

The Summary now answers "what do I have and what stands out" on one screen:

- An estate strip: firewalls, HA pairs and how they were established,
  standalone firewalls, device groups, templates and stacks, rules, rules
  pinned to firewalls, disabled rules and VPN tunnels, with how many firewall
  files are attached.
- **What stands out**: findings from this configuration, most serious first,
  marked blocker, work or note. A finding opens to show the firewalls, pairs,
  device groups or rules it is about, and links to the view or report that
  holds the evidence.
- Rules by type, with total, disabled and targeted.
- **Reports**, in five tabs: Pre-sales, Scoping, Engineering, Clean-up and
  Evidence.

Every figure comes from one model of the configuration, and Local checks that
model against itself before it renders anything: a report is refused when two
ways of counting the same thing disagree.

## Reports

| Report | Tab | Formats |
|---|---|---|
| Configuration summary | Pre-sales | Text, Excel, PDF |
| Scoping inputs and readiness | Pre-sales | Excel, Text, PDF |
| Scope per firewall pair | Scoping | Text, Excel, PDF |
| Policy per firewall | Scoping | Text, Excel, PDF |
| SCM migration preparation pack | Scoping | ZIP |
| Rule list per pair | Engineering | Excel, CSV |
| Effective rules per firewall | Engineering | Excel, CSV |
| Resolved rules for a pair or device group | Engineering | Excel, CSV, XML, JSON |
| Unused objects | Clean-up | Excel, CSV |
| Duplicate objects | Clean-up | Excel, CSV |
| Disabled rules | Clean-up | Excel, CSV |
| Names over the limit | Clean-up | CSV, Excel |

Each text, Excel and PDF document opens with an "At a glance" block and the
date it was prepared, and states the source file and its SHA-256. The Pre-sales
and Scoping documents, the rule lists and the names report also state the Local
version, how many firewall files were attached and how they were identified,
how the HA pairs were established, and what the document does not establish.
The CSV rule lists and names list are plain tables. A PDF holds summaries, and
the scope per firewall pair has one section per pair; the full rule lists are
in the Excel and CSV reports.

- **Scope per firewall pair** gives, for each HA pair or standalone firewall
  and each of its virtual systems: the device-group path, the rules that apply
  from each level, rules by type split into local and inherited and into
  targeted and not, the targeted rules by what Strata Cloud Manager does with
  the target, routers and their protocols, tunnels, GlobalProtect, firewall-local
  configuration, and work items as counted statements.
- **The preparation pack** holds the model as JSON, one CSV per sheet of the
  scope workbook and one rule list per pair, to fill your own scoping workbook.
- **Scoping inputs and readiness** is the former SCM estimator without its day
  figures: the counted inputs with their basis, and the readiness findings with
  the Palo Alto Networks page each was read from.
- **Names over the limit** lists names over 31 characters, which Palo Alto's
  migration page names as a conflict check without saying which types it
  covers, and names over the documented Strata Cloud Manager limit where one is
  published. The migration compresses long names; it does not refuse them. A
  limit that was not found on a vendor page is shown as not established.

### Resolved rules for a pair or device group

Strata Cloud Manager keeps a rule target only on security rules, and not for
virtual-system or tag targets. For a pair, a firewall or a device group you
choose, this report extracts either the targeted rules from Shared and the
groups above that reach it, or every rule that reaches it, in the order
Panorama pushes them and with the target removed. The XML holds the native rule
entries; the JSON lists the same rules with their fields as read, not in the
Strata Cloud Manager API's format. Each rule carries the order check of the
rule-target plan where the plan made one, because a rule moved out of a
parent's rulebase changes position relative to the rules that stay there.

## Clean-up of a Panorama working copy

Three clean-ups in the Reports block, Full edition, each with a preview. Each
builds a new working copy from the uploaded file and offers it only after its
checks pass; if a check fails, nothing is saved and the refusal names the
check. Each gives a cleaned XML, a workbook listing what changed, and a proof
pack.

- **Remove disabled rules.** Checks: every firewall receives the same enabled
  rules in the same order; the rules removed are exactly the chosen disabled
  rules; nothing else in the file changed; the saved copy is the checked copy.
  The result names the objects that became unused.
- **Remove unused objects.** An object is unused when nothing in the file
  refers to its name from the scope that defines it or any scope below it.
  Objects that a firewall's own configuration names stay, when the firewall
  files are attached. So do objects that hide a tagged object of the same name
  and objects that only disabled rules use; each is listed with its reason.
  Custom applications are removed only when you choose that type.
  Checks: every firewall's rule lists are identical; every remaining reference
  resolves to the same definition as before; the file differs only by the
  chosen objects; the saved copy is the checked copy.
- **Remove duplicate objects.** An identical copy in a device group that
  shadows the same object above it is removed. Objects with the same definition
  under different names are merged for addresses, address groups, services and
  service groups only, with a check that compares every rule with its
  references resolved to their definitions, per firewall. The same name with
  different definitions in different scopes is listed as a risk and never
  changed.

Each clean-up starts from the uploaded file. To run a second clean-up on the
result of the first, download the cleaned XML and load it.

## HA pairs

Local now says which two firewalls form a pair, and on what evidence. A pair is
established when two HA-enabled members of one template stack, or of one device
group, have the same HA group id and, where both are known, link addresses
that point at each other. HA settings are read from the firewall files and from
templates and template stacks. A pair that only host names suggest is labelled
inferred. Firewalls that cannot be told apart are reported as not established:
for example four HA firewalls in one stack with one group id and the same two
link addresses.

## One set of figures on every Panorama screen

- **Unused objects** now shows the same analysis as the report and the
  clean-up, in three sections: removable, left in the file with the reason, and
  used only by disabled rules. The report's CSV names the section in its first
  column. The earlier list could include objects that are in use.
- **Security rules** and **NAT** list every rule of every scope, Shared
  included, with the device group, the rulebase, the rule's own disabled state
  and its target.
- **Device-groups** shows the rules and objects each group defines.
- Rule detail shows a rule's target.

## Rule tables

The Palo Alto rule tables scroll sideways with the number and name columns
pinned. Drag a column edge to resize it; Wrap, Density, a column chooser and
Reset layout are on the table bar, and the layout is remembered in the browser
for each view. Device group and Rulebase are separate columns.

## Reports for the other platforms

The Summary of a Cisco ASA, Cisco FMC, Check Point, FortiGate, FortiManager or
standalone Palo Alto configuration has the same Reports block, listing the
reports that already existed for that platform. No report was added for them in
this version.

## Changed from 2.0.7.18

- The SCM estimator is now the **SCM scoping workbook**: no Effort sheet, no
  day figures, no day rate. Its route and its local MCP tool keep their names;
  the JSON schema is `nc.scm-scoping.v1`.
- `NETCONVERTER_PARTNER_TOOLS` no longer hides anything. The setting is still
  read and has no effect.
- **Rules with a target** is one figure everywhere: every rule that carries a
  target. Rules with an empty "all but" target and targeted rules that reach no
  firewall are counted beside it as its parts. Earlier the census left out the
  empty "all but" targets, so one workbook could show two totals.
- A second copy of the Panorama in the bundle folder no longer removes the
  firewall files from the figures: an identical copy is skipped with a note,
  and another manager's file gives a warning while the firewalls still attach.
  A different manager file larger than 32 MiB still leaves discovery
  incomplete, and Local says so.
- Firewall-local configuration is counted for every rule type and object type
  and listed per firewall.
- Shared gateways, Panorama's own HA peer, settings held on a template stack,
  static routes under logical routers and DNS proxies under a virtual system
  are now read where Palo Alto's command hierarchy puts them.

## Limits in this version

- The rule-target clean-up still changes only what it can prove leaves every
  firewall's rule lists unchanged (level 1). A Panorama with no rule targets at
  all is not produced by this version.
- Clean-up needs memory for a large file. A 54 MiB synthetic Panorama needed
  `NC_EDITOR_FILE_MIB` raised from 32 to 64 and `NC_EDITOR_INDEX_MIB` raised
  from 256 to about 680, took about three minutes to generate and used about
  6 GiB. A 107 MiB export took about three minutes and 5 GiB with the index
  budget at 1536. Previews took about ten seconds. A refusal for either of
  those two settings names it. The container's own memory limit is separate:
  `NC_API_MEMORY` is 4 GiB unless you raise it, so raise it too for such files.
- Without firewall files, HA pairs are established only from templates, and
  firewall-local use is not seen: the reports say so.
- A file that does not establish its device-group tree gets no per-firewall
  reports, and the others say "not established" where a figure depends on the
  tree.
- Four Panorama figures are read at paths that Palo Alto's pages do not
  establish (administrator roles under `panorama`, access domains, plugins,
  collector groups). Where nothing is found at such a path, the reports say so
  instead of showing zero.
- The old "Unused objects", "Security rules" and "NAT" views of platforms other
  than Panorama are unchanged.
- A cleaned XML has not been imported into a Panorama, and nothing was run
  through Palo Alto's migration to Strata Cloud Manager.

## API and MCP

- `GET /api/pa/scope.json`, `GET /api/pa/reports`,
  `GET /api/pa/reports/{id}.{txt|xlsx|pdf|csv|zip|xml|json}` and
  `GET /api/pa/unused.json`, each bound to the SHA-256 of the loaded file.
- `GET /api/pa/census/rows` serves full rows for security and NAT rules of
  every scope, and each row of every rule type carries its target.
- `POST /api/editor/panorama-object-cleanup` (Full edition) previews or
  generates a clean-up; its three downloads are under
  `/api/editor/drafts/{draft}/panorama-object-cleanup/`.
- Local MCP tools: `panorama_scope`, `panorama_report` and, in the Full
  edition, `editor_panorama_object_cleanup`, which previews unless `preview` is
  false. `scm_estimator` returns scoping inputs and readiness findings and no
  effort figure, and is always listed.

## Help

Help describes the Summary, the Reports block, the clean-ups and their checks,
and the new routes and tools. The release row, the API rows and the MCP
paragraph name this version's changes.

## Verification

The tests written for this version use synthetic configurations only: a
generated estate of fourteen firewalls whose expected figures come from its own
parameter table.

Tests at this candidate's head: the host test list (121 files) gives 2,156
tests passed and 16 failed. The 16 fail on this machine because they need
private captures that are not in the repository: they are older tests of other
views, and they fail the same way on 2.0.7.18. Every test file in the
repository was also run on 2.0.7.18 and on this version's branch before its
last polish: the same 37 tests failed on both, by name, and none failed only on
this version. The page tests, with the `jsdom` package installed outside the
repository, give 391 tests in 27 files: 387 passed and 4 failed; the same 4
fail on 2.0.7.18. The Help check passes its 235 checks.

`scripts/test-runtime.sh` was run on an image built from this head and passed:
28 tests, the collector checks and 658 runtime file hashes.

Compared on real Panorama exports, read on the developer's machine and not
kept: one estate of 74 firewalls and 17,696 rules against a document set made
independently of Local, and three estates of 137, 36 and 12 firewalls against
analyses written independently from definitions. Headline counts, the policy
figures of every firewall context and every ordered rule list agreed; where two
members of an HA pair receive different rules, Local reports each member and
the independent documents had reported one figure for the pair. On the estate
of 74 firewalls, removing 4,003 disabled rules passed its four checks, and the
cleaned file's enabled rule lists were equal, rule by rule and in order, to the
enabled rules of the independent list.

The same eleven configurations of other platforms (Cisco ASA, FortiGate,
standalone Palo Alto, a Cisco FMC capture and two Check Point captures) were
loaded in 2.0.7.18 and in this version and returned identical results.

Checked in Chrome on an image built from this head, with the synthetic estate:
the Summary and a finding's evidence, the Reports block, the Unused objects
view, the Security rules table with its Shared rules, the Device-groups tree,
and no console error. On an image built before the last polish: column resize
and its remembered layout, the clean-up dialog for disabled rules from preview
to the passed checks, and two walk-throughs of every Panorama view and of the
other platforms' views beside 2.0.7.18. Those walk-throughs found the older
views contradicting the new reports, which this version then corrected, and
three older defects outside Panorama that are not fixed here: the FortiGate NAT
and static route tables show no rows, a Check Point collector ZIP is not listed
in Files, and the Cisco ASA checks report network objects with object NAT as
unresolved.

Palo Alto's pages were read on 2026-12-22 for the name limits, the HA settings,
the Strata Cloud Manager prerequisites and the configuration paths this version
reads. The pages do not print XML paths; paths were checked against the
documented command hierarchy.

Not run: importing a cleaned XML into a Panorama, Palo Alto's migration tool
and any device; cloud jobs and cloud files; Check Point pages in a browser;
the seven platform lanes, upgrade and rollback, installer acceptance and
Windows. This source candidate does not establish public availability.
