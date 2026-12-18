# NetConverter Local 2.0.7.18

NetConverter — by ValeronLabs LLC

This version lets you edit a complete Panorama export in the Full edition and
generate a cleaned copy of it. Local never writes to a Panorama or a firewall,
and it never changes the file you uploaded: opening the export makes a working
copy, every edit is saved as a new revision in that working copy, and each
cleaned copy is a new working copy. The Light edition has no editing and no
cleaned copy.

## Editing a Panorama

A complete Panorama export (one XML file) now opens in an editable working
copy in the Full edition. Field edits, rule order, create, clone, delete, Undo
and download work as for the other editable captures. The uploaded file is not
changed.

These stay read-only, as before: device-group and firewall copies taken from a
Panorama, and Cisco FMC, Check Point management and FortiManager captures.
Preview, commit and Undo are refused for them and the captured revision is
preserved.

### Changing a rule's target or device group

Two rule actions are the only way to change a rule's target or device group.
The ordinary field edits of target, devices and virtual systems stay locked.

- **Change target…** lists the firewall contexts of the rule's scope, by serial
  or serial and virtual system, with **Negate (all but the ticked firewalls)**
  ticked when the target lists the firewalls to leave out. You can also remove
  the target.
- **Move to device group…** moves a rule into another device group (the rule's
  own group is left out). A move goes only into a device group, never to
  Shared, and keeps the rule in its pre- or post-rulebase. Place the rule at the
  top or the bottom of that rulebase, or before or after a rule of the same type
  in it, and choose whether the target is removed or kept. The list offers the
  first 500 rules of the chosen group, with the total. A rule is not copied into
  several groups.

Both are offered only for a rule whose capabilities allow them, and only when no
other change is pending; otherwise they are disabled with the reason. Nothing
changes until you save.

### The Panorama rule-list effect

Every preview of an edit on a Panorama working copy shows the **Panorama
rule-list effect**: a comparison of the rule lists Panorama pushes to each
firewall context, the uploaded file against the candidate. It shows the
firewall contexts whose list differs (at most 50, with the total), what the
comparison covers and what it does not establish. It also counts the changes
outside the rulebases (objects, templates, device settings) and says they are
not compared. When the clean-up plan would hold a move back for a check, the
preview warns and names the names involved.

Saving asks you to confirm when the working copy gives a firewall context a
different rule list from the uploaded Panorama, or when the effect is not
established, for example when the file has no device-group tree. Every save
asks: Save changes, Ctrl or Cmd+S, Save and export, and saving before an
assessment.

## Generate cleaned XML

In the Rule targets view of the Full edition, **Generate cleaned XML** applies
the plan's changes in a new working copy, under the clean-up options in force.
Only the entries whose outcome is “changed” are applied; a target the options
leave is not touched. With the default options the targets Strata Cloud Manager
converts are left as they are.
Generation starts from the uploaded file: changes saved in a working copy are
not in the cleaned copy, and the page says so when the session has them.

It then checks the cleaned file four ways: every firewall context's rule lists
are identical in content and order to the uploaded file's; the rule targets
are classified as the plan predicted; the document equals the predicted
document; and the saved copy equals the checked copy. Generation also refuses
when the number of rules with a device-tag target or the number of rules whose
target the tool does not recognise differs from the uploaded file's, or when
the number of targeted rules differs from the prediction. Only when every
check passes does it offer three
files, bound to the SHA-256 of the uploaded file and of the result:

- the cleaned XML,
- the target plan workbook (Excel) for the cleaned copy,
- the comparison pack (ZIP) for the cleaned copy: the rule lists and a README
  that names the result and its limits.

The downloads are named `<source file name without its extension, with
characters other than letters, digits, _, . and - replaced by _>-cleaned-<result
SHA-256, first 12>.xml` (`pano.xml` gives `pano-cleaned-<12 hex>.xml`),
`panorama-targets-<source SHA-256, first 12>-cleaned-<result SHA-256, first
12>.xlsx` and `panorama-target-proof-<source SHA-256, first 12>-cleaned-<result
SHA-256, first 12>.zip`; the routes end in `cleaned.xml`, `report.xlsx` and
`proof.zip`.

When a check fails, nothing is saved and nothing is offered, and the message
says which check failed. Generation is refused, with a sentence, for a file
without an established device-group tree, for a plan that was not confirmed by
the comparison of the rule lists Panorama pushes, for a plan that changes
nothing under the options, and for a file over the editor's limits.

Each generation stores a new working copy, so a second click stores a second
one. The three downloads are built on demand and refuse once the working copy
has changed.

### What the comparison is

The comparison is the same as in 2.0.7.17: a comparison of the rule lists
Panorama pushes, for the firewalls and device-group membership in this file. It
is not proof of how the firewalls behave.

- Rules configured on the firewalls themselves are not observed: a Panorama
  file does not hold them.
- Objects, templates and device settings are not compared.
- Which firewalls a device tag selects is not worked out.
- Strata Cloud Manager's own migration is a separate acceptance step.

## Rule targets view, every edition

The Rule targets view also gains these, read-only, in every edition:

- A rule's detail lists **Target lists**, what the target names (each firewall
  serial with its device name where the file gives one, the virtual systems it
  names and its device tags), and **Reaches**, the firewall contexts the rule
  reaches where the file establishes that (the first 20, then how many more).
  Reach reads **Not established** for a file without a device-group tree, a
  device-tag target and a target form the tool does not recognise. A firewall
  reached only in part is marked.
- **Rules for a firewall** lists the rules Panorama pushes to one firewall
  context, of the rule type you choose (Security by default), in evaluation
  order, with the count for each rule type. A rule whose target the tool cannot
  resolve to firewalls is marked **Target not resolved**. Rules configured on
  the firewall itself are not in a Panorama file and are not listed.
- With `NETCONVERTER_PARTNER_TOOLS=true`, the **SCM estimator (Excel)** button is
  offered in this view as well as in the Device-groups view. It uses the default
  clean-up options.

## How to use it

1. Open a complete Panorama export in the Full edition.
2. Open **Rule targets**.
3. Choose the clean-up options, or keep the defaults.
4. Choose **Generate cleaned XML**.
5. Download the cleaned XML, the target plan workbook and the comparison pack.

Or, to change one target or move one rule by hand, open the working copy, use
**Change target…** or **Move to device group…**, read the Panorama rule-list
effect in the preview, then save.

## Limits in this version

- Level 1 only: the plan changes only what leaves every firewall context's rule
  lists identical in the comparison. Order checks, copying a rule into several
  groups and creating sub-groups are not in this version.
- The whole-file text editor, **Clean up objects** and **Replace references**
  are not available on a Panorama working copy.
- Size: a Panorama XML over 128 MiB is refused by the Rule targets view and by
  generation with “Panorama XML exceeds the 128 MiB review limit”; no setting
  raises that limit. Generation and editing are also bound by the editor's file
  limit, `NC_EDITOR_FILE_MIB` (default 32 MiB, at most 512), and by its index
  budget, `NC_EDITOR_INDEX_MIB` (default 256 MiB, between 64 and 2048).
  Generation's refusals for those two name the variable to raise; raise it and
  restart the
  appliance, and give Docker enough memory. The 128 MiB refusal names none.
- **Rules for a firewall** cannot list the whole-firewall context of a firewall
  that one device group lists both whole and by virtual system.
- A gateway timeout during generation does not tell whether a working copy was
  made: the page says so and asks you to check the working copies before
  generating again.
- A target or device-group change is saved only with the candidate revision of
  its preview, so an MCP client must preview the change before it commits it.
- A Panorama export with templates and no device groups opens read-only.
- A source file that is a Panorama API response, the configuration wrapped in a
  `response` element, is read and checked through the wrapper, and the cleaned
  copy keeps the wrapper. Export the configuration itself from Panorama, or
  remove the wrapper from the cleaned file, before using it elsewhere.
- The cleaned XML has not been imported into a Panorama and has not been run
  through Palo Alto's migration to Strata Cloud Manager.
- Per-firewall packages exported with 2.0.7.11 to 2.0.7.16 can hold rules that a
  firewall does not receive, as the 2.0.7.17 notes say. Export them again with
  this version.

## API and MCP

Routes under `/api/editor/`, Full edition only: the rule scope read, Generate
cleaned XML (`POST /api/editor/panorama-cleanup`) and its three downloads. Two
local MCP tools, `editor_rule_scope` and `editor_panorama_cleanup`, and
`firewall_effect` in the result of `editor_preview` for a Panorama working
copy. The two tools are not listed in the Light edition and refuse there;
`editor_preview` stays listed in Light and refuses an edit with the edition's
sentence, so nothing there returns `firewall_effect`.

## Help

The Panorama section of Help describes Change target…, Move to device group…,
the Panorama rule-list effect, Generate cleaned XML, the target lists, reach
and Rules for a firewall. The release row, the API rows and the MCP paragraph
name this version's changes.

## Verification

The tests written for this version use synthetic configurations only.

Checked on a lab Panorama, PAN-OS 11.2.15, for 2.0.7.17 and unchanged: how
Panorama writes empty, negated and tag targets, the ancestor-precedence setting,
and the device-group tree, rule inventory and target forms of one large estate's
configuration. Nothing about a device was checked for editing or for generating
a cleaned copy: no cleaned file was loaded onto a Panorama. Not checked against a
device: the rule lists Panorama pushes to a firewall (the lab had no licensed
firewall slot), and Strata Cloud Manager's own migration.

Tests at this candidate's head: the host test list (102 files) gives
1,424 tests passed and 16 failed.
The 16 fail on this machine because they need private captures that are not in
the repository: they are older tests of other views. The node tests that need no
simulated browser (`tests/panorama-targets.test.cjs`,
`tests/editor-state.test.cjs` and `tests/panorama-census.test.cjs`) pass, 183
tests. With the `jsdom` package installed outside the repository, all 22 node
test files give 285 tests: 281 passed and 4 failed. The 4 also fail on the
released 2.0.7.15 and are not from this version. The test of the new editor
panels is among those that pass.

Not run: `scripts/test-runtime.sh` on a candidate image, the seven platform
lanes, upgrade and rollback, installer acceptance, Windows, importing a cleaned
XML into a Panorama, Palo Alto's migration tool, and any device. This source
candidate does not establish public availability.
