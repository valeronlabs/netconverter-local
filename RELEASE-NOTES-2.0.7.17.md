# NetConverter Local 2.0.7.17

NetConverter — by ValeronLabs LLC

Nothing in this version changes a configuration. It does not edit a Panorama
and does not write a cleaned configuration. Everything below reads and
reports.

## Rule targets

A rule's target pins it to some of a device group's firewalls. When you load a
Panorama, the new **Rule targets** view lists every rule that has a target, for
every rule type: security, NAT, decryption, PBF, application override, QoS,
authentication and the rest. The view is in every edition. It sorts every
targeted rule by its case and by what Strata Cloud Manager does with its
target, and plans a clean-up under options you choose, with defaults that leave
the targets SCM converts.

### The ten cases

Each case is given with the sentence the view and the workbook give for it.

- **Reaches every firewall in scope**: The rule reaches every firewall in its
  scope, so the target can be removed.
- **Reaches one device group**: The rule reaches exactly the firewalls of one
  device group below its scope, so it can move to that group without a target.
- **Reaches several device groups**: The rule reaches exactly the firewalls of
  several device groups below its scope, so it can be copied to each of them
  without a target.
- **Whole firewalls or HA pairs inside a group**: The rule reaches only some of
  the firewalls of one device group, and no whole device group matches them. It
  needs a manual rework.
- **Splits a template stack**: The rule reaches only some of the firewalls of
  one device group, including some but not all of the firewalls in a template
  stack, such as one firewall of a pair. It needs a manual rework.
- **Spans device groups**: The rule reaches parts of more than one device
  group, and no set of whole device groups matches them. It needs a manual
  rework.
- **Reaches no firewall**: The rule reaches no firewall in its scope, so it
  applies nowhere. Decide whether to delete it or correct the target.
- **Uses device tags**: The target uses device tags, which cannot be resolved
  to firewalls from the configuration alone.
- **Names virtual systems of a firewall listed whole**: The target names
  virtual systems of a firewall its device group lists whole; the reach cannot
  be established from this file.
- **Target not recognised**: The target holds something the tool does not
  recognise, so which firewalls it reaches is not established. It needs a
  manual check.

### What Strata Cloud Manager does with a target

From “Configure Rule Targeting” (Strata Cloud Manager, updated 2026-09-03,
read 2026-12-16):

- “Currently, rule targeting is supported only for security rules configured
  in folders.”
- “the migration service converts those targeting settings to the
  enabled-devices format and marks the rules as disabled so they are ready for
  you to review and re-enable.”
- “Rules that target specific virtual systems or device tags in Panorama are
  not migrated with targeting intact because multi-vsys targeting is not
  supported in Strata Cloud Manager.”

The view puts each targeted rule in one of five classes: **Converted by SCM,
disabled for review**, **Targeting not carried to SCM**, **No SCM equivalent
for this rule type**, **Reaches no firewall today** and **SCM handling not
established**. A rule whose class is not established, or that reaches no
firewall today, is never changed. From “Push a Policy Rule to a Subset of
Firewalls” (Panorama Administrator's Guide, updated 2026-10-14): “If you
Install on all but specified devices and do not select any firewalls, the rule
is not added to any of the firewalls in the device group.” So an empty
all-but-specified target reaches no firewall.

### Clean-up options

The options choose what the plan may change. A rule the options leave keeps its
target. The defaults are these:

| Kind of target | Default | Why |
|---|---|---|
| Security rule whose target lists firewall serials only | Leave | SCM's migration converts this target and marks the rule disabled so it can be reviewed and re-enabled. Leaving the target keeps the rule in that review. |
| Target names virtual systems or device tags | Clean up | SCM's migration does not carry this targeting across intact. The page does not say what happens to the rule instead. |
| Decryption, PBF, NAT, application override, QoS, authentication and other non-Security rules | Clean up | SCM currently supports rule targeting only for security rules configured in folders, so these targets have no equivalent there. |
| Redundant target (lists every firewall the rule reaches anyway) | Follows its class | The target lists every firewall the rule reaches anyway, so removing it leaves the rule lists Panorama pushes identical for this file. The rule would then reach any firewall added to the group later. |
| Empty "all but specified devices" target | Never changed | The rule reaches no firewall today; removing the target would push it to all of them. The question for these is whether to delete the rule. |

The first three can be set to Leave or Clean up. A redundant target follows its
class by default, or every redundant target can be cleaned up or left at once.
**Use the defaults** goes back to this table. When a file does not establish
its device-group tree, the options have no effect on it.

### What “changed, rule lists identical” means

The level 1 plan is the set of changes, under the clean-up options shown, that
are meant to leave the rule lists Panorama pushes identical in content and
order. The comparison result says whether that was confirmed for this file.

Each plan is checked by a comparison of the rule lists Panorama pushes: the
tool applies the plan to a copy of the configuration and compares, for each
firewall context in a device group, the rule list Panorama pushes before and
with the plan applied. When the comparison passes, the view says: “The level 1
plan passed its comparison of the rule lists Panorama pushes: with the plan
applied, the rule list Panorama pushes to each firewall context in a device
group is identical in content and order.” A move whose firewall context differs
in the comparison is taken out of the plan and held back for a check. If the
lists still differ after that, the tool reports that the plan failed its own
comparison and changes nothing (the routes answer HTTP 422 with that message).
When the plan was not confirmed, for example because the device-group tree
cannot be established from the file, the view says: “The level 1 plan was not
confirmed by a comparison of the rule lists Panorama pushes.” and gives the
reason.

The view and the sign-off sheet name the result: “This is a comparison of the
rule lists Panorama pushes, for the firewalls and device-group membership in
this file. It is not proof of how the firewalls behave.” The comparison pack's
README names it in its title. The view, the sign-off sheet and the README list
what the comparison covers:

- It compares the rules pushed from Panorama, of every rule type and the
  default security rule overrides, for every firewall context in a device
  group, in evaluation order.
- It does not compare rules configured on the firewall itself.
- It does not compare the values of the objects, profiles and other settings
  that the rules refer to.
- It does not cover firewalls that sit in no device group.
- It does not work out which firewalls a tag target selects; a rule with a tag
  target counts as reaching every firewall in its scope, and any change to that
  target counts as a difference.
- It does not work out which virtual systems a target reaches when it names
  virtual systems of a firewall that its device group lists whole; such a rule
  counts as reaching that firewall, and any change to that target counts as a
  difference.
- It does not work out which firewalls a target reaches when the target holds
  something the tool does not recognise; such a rule counts as reaching every
  firewall in its scope, and any change to that target counts as a difference.
- A rule type the tool does not recognise is compared rule by rule, each rule
  counted as reaching every firewall in its scope; the tool proposes no change
  to it.
- It takes the device-group tree from each file's hierarchy evidence; without
  complete hierarchy evidence a plan is not confirmed by the comparison and two
  files are not compared.

The device-group tree is taken from the file's hierarchy evidence (the readonly
section of a native export, or the hierarchy block NetConverter's Panorama
collector writes). Each also lists what this comparison does not establish:

- Rules configured on the firewalls themselves are not observed: a Panorama
  file does not hold them.
- The result holds for this snapshot: a firewall added to a device group later
  would receive every rule of that group that has no target.
- Strata Cloud Manager's own translation of the configuration and checks on
  the firewalls are a separate acceptance step.

### Documents

- **Target plan (Excel)** is a sign-off workbook with the sheets Summary,
  Current state, Proposed changes, Needs a check or a choice, Manual, Outcome
  per firewall and Sign-off. It contains no formulas. Proposed changes has a
  Placement column for each move, such as "Pre-rulebase of C, place 1 of 2 at
  the top", and a Reason column; each destination's moves are listed in
  placement order, so applying the rows one by one in sheet order gives the
  order that was compared. The detail panel and the rules route show the same
  placement.
- **Comparison pack (ZIP)** holds the rule lists Panorama pushes to every
  firewall context, before and with the level 1 plan applied, as CSV, with a
  manifest of SHA-256 hashes and a README that names the result and its limits.
- **Compare with another export** compares the loaded Panorama with a second
  Panorama file from the workspace. For each firewall context it shows whether
  the rule list has the same content and the same order, and what was added,
  removed or moved. You can use it to check a change you made by hand in
  Panorama.

The view's analysis runs when you open it, not when you load the file. The
toolbar search and **CSV (this tab)** are turned off in this view.

### API and MCP

Read-only routes under `/api/pa/targets/`: summary, rules, effective,
`report.xlsx`, `proof.zip` and compare. The summary, rules, workbook and
comparison pack routes take the five options `converts`, `loses_targeting`,
`no_equivalent`, `redundant` and `empty_exclude`; the rules route also filters
by `scm_class` and `outcome`. Two read-only local MCP tools,
`panorama_target_summary` and `panorama_target_rules`, return the summary and
the rules.

## Limits in this version

- It changes nothing. Applying a plan is planned separately.
- A move is held back for a check when a name it refers to is also used in a
  device group on the way, or when objects defined in ancestors take
  precedence; whether such a move is harmless is checked on a lab Panorama
  before this is relaxed.
- A move that passes other rules reaching the same firewalls, live or
  disabled, is held back for a check: it is listed with the rules it passes.
  Whether such a move is harmless is not checked in this version.
- When a file has no complete device-group hierarchy evidence (for example a
  capture whose readonly section and hierarchy block are both missing), no
  change is cleared, the changes are held back, cases and reach are shown as
  not established, and the plan is not confirmed. Take the capture again with
  the hierarchy evidence.
- A Security rule whose target names virtual systems of a firewall that its
  device group lists whole is listed as manual under the default options; with
  Target names virtual systems or device tags set to Leave, it is left by the
  options (a non-Security rule with such a target follows the non-Security
  option instead).
- Copying a rule into several groups and creating a child device group for a
  rule whose case is Whole firewalls or HA pairs inside a group are proposed,
  not applied.
- A Security rule whose target uses device tags is listed as manual under the
  default options; with Target names virtual systems or device tags set to
  Leave, it is left by the options (a non-Security rule with such a target
  follows the non-Security option instead). The tool does not resolve tags.

## Fixed

- A rule `<target>` that lists no firewall now reaches every firewall in scope
  when it is not negated, and no firewall when it is set to all but specified
  devices with none specified, as Panorama's guide (Push a Policy Rule to a
  Subset of Firewalls, updated 2026-10-14) says. This applies to the
  Device-groups view's Export deliverables, `scripts/gen_pa_deliverable.py`, the
  per-firewall export and the Rule targets view. In the per-firewall export,
  versions 2.0.7.11 to 2.0.7.16 read the second kind as reaching every
  firewall: a per-firewall package made with one of them can hold rules that
  firewall does not receive. Re-export any such package with this version.
  Versions up to 2.0.7.10 refused such a target and exported nothing for it. In
  the Device-groups view's Export deliverables, versions up to 2.0.7.16 read
  the first kind as reaching no firewall and the second kind as reaching every
  firewall, and worked out the shadowed-rule and duplicate-rule findings from
  that reading: regenerate those deliverables with this version.

## Users in policies

The census now counts the rules that match on users, groups and HIP profiles.
These are counts only: no user, group, profile or domain name is shown, stored
or exported. Panorama Summary shows the counts, and two readiness items report
them: **Rules that match on users or groups** and **Rules that match on HIP
profiles**. The Palo Alto pages read do not say how the migration carries user
and group names across. Read on 2026-12-16: “Strata Cloud Manager and Panorama
Feature Parity” (updated 2026-12-11) has rows for Cloud Identity Engine and
Dynamic User Groups and no row or sentence on User-ID, group mapping, source
users or HIP; “Migrate Configurations From Panorama to Strata Cloud Manager
(NGFW)” (updated 2026-12-11) says “templates and template stacks are converted
into configuration snippets” and says nothing on LDAP, group mapping, User-ID
or server profiles.

The census also counts group-mapping entries and LDAP server profiles in
templates. Limit: group-mapping entries and LDAP server profiles are counted
inside templates only. An entry that sits in a template stack's own
configuration or outside a template is not counted, so the two counts can come
out low on such a file.

## Help

The Panorama section of Help describes the Rule targets view: the cases, what
Strata Cloud Manager does with a target, the clean-up options and their
defaults, and what the comparison covers and does not establish. The release
row, the estimator row and the API rows name this version's changes.

## Partner tool, off by default: Panorama to SCM estimator

Set `NETCONVERTER_PARTNER_TOOLS=true` to turn on the estimator. Its module
1.2.0 takes seven inputs for targeted rules:

- **Security rules whose target SCM converts and disables for review**
- **Rules whose virtual-system or tag targeting SCM does not carry across**
- **Targeted rules of types SCM cannot target**
- **Rules that reach no firewall today**
- **Targeted rules whose SCM handling is not established**
- **Targets the clean-up plan changes before migration**
- **Further targets the options leave, which the plan could clean up**

Targeted rules are counted by how Strata Cloud Manager handles their target,
with the default clean-up options. The effort lines priced from them are:
Review and re-enable security rules SCM converts and disables; Rework targets
SCM does not carry across (virtual systems, device tags); Rework targets on
rule types SCM cannot target; Assess targets whose SCM handling is not
established; Decide on rules that reach no firewall today; Review and sign off
the target clean-up plan; and, as an optional line, Optional: clean up further
targets the options leave. No line prices every targeted rule as rework. A rule
counts as changed by the clean-up plan only when the plan passed its comparison
of the rule lists Panorama pushes. Inputs that no effort line uses are marked
"not priced" on the workbook's Inputs sheet. Two more inputs are shown and not
priced: **Rules that match on users or groups** and **Distinct user and group
names in rules**.

## Verification

The tests written for this version use synthetic configurations only. The 16
failing tests are older tests of other views that need private captures.

Checked on a lab Panorama, PAN-OS 11.2.15: how Panorama writes empty, negated
and tag targets, the ancestor-precedence setting, and the device-group tree,
rule inventory and target forms of one large estate's configuration. Not
checked against a device: the rule lists Panorama pushes to a firewall (the lab
had no licensed firewall slot), and Strata Cloud Manager's own migration.

Nothing could be pushed from the lab Panorama (it had no licensed device slot),
and its CLI has no preview of the merged per-firewall rules. For what Panorama
pushes to a firewall, and for Strata Cloud Manager:

- The merged rule order a firewall receives follows “Device Group Policies”
  (Panorama Administrator's Guide, updated 2026-09-28, read 2026-12-16): the
  firewall evaluates pre-rules “in the order of highest to lowest level” and
  post-rules “in the order of lowest to highest level”; local firewall rules
  sit between the pre-rules and the post-rules; the default rules come last and
  apply only to the Security rulebase. Not checked on a device.
- The reach of an empty "all but specified devices" target follows “Push a
  Policy Rule to a Subset of Firewalls” (Panorama Administrator's Guide,
  updated 2026-10-14). Not checked on a device.
- Palo Alto's pages read do not say which object value a rule inherited from an
  ancestor uses in a child device group. A move that could depend on it is held
  back for a check.
- Whether a target naming `vsys1` on a single-vsys firewall counts as naming
  "specific virtual systems" for Strata Cloud Manager's migration is taken from
  the wording of “Configure Rule Targeting” (updated 2026-09-03) and not
  tested.
- Strata Cloud Manager itself: no migration was run through a tenant. What SCM
  does with a target is taken from “Configure Rule Targeting” (updated
  2026-09-03), read 2026-12-16.

Tests at this candidate's head: the host test list (92 files) gives 1,171
passed, 6 skipped and 1 expected failure; 16 tests fail on this machine
because they need private captures that are not in the repository. The node
tests of the Rule targets page (85) and of the Panorama census (26) pass.

Not run: `scripts/test-runtime.sh` on a candidate image, the seven platform
lanes, upgrade and rollback, and installer acceptance on any platform. That
Panorama accepts a configuration changed as proposed was not checked (the tool
proposes and does not apply). This source candidate does not establish public
availability.
