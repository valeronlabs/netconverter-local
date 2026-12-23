# NetConverter Local 2.0.7.20

NetConverter — by ValeronLabs LLC

This version can make a copy of a Panorama export in which no rule has a target,
with every firewall still receiving the same rules in the same order. It also
fixes five defects in the Files view and in other platforms' views and hardens
how Local reads ZIP files. Local still never writes to a Panorama or a firewall
and never changes the file you uploaded.

Local reports counts, findings and their basis. It does not state hours, days,
cost or price.

## Remove every rule target

Strata Cloud Manager carries rule targets only in part. Palo Alto's pages, read
on 2026-12-23, say that the migration converts the device target of a security
rule and leaves that rule disabled for review, that a target by virtual system
or device tag is not carried with its targeting, and that rule targeting exists
there for security rules only. A Panorama that pins rules to firewalls
therefore arrives with rules to re-enable one by one and with rules of other
types that can apply more widely than before.

**Remove every rule target** is in the Clean-up tab of the Summary's Reports
block and needs the Full edition. It works on a new working copy.

How the copy is made: in each pre rulebase, the rules before the first one whose
target separates firewalls below its device group stay where they are. From that
rule on, each rule is placed in the device groups of the firewalls it reaches,
at the same place in the order, without its target. In a post rulebase, which a
firewall gets from its own device group upward, it is the other way round: the
rules after the last such rule stay, and that rule and those before it are
placed. A target that separates no firewalls is removed where the rule stands.
Where a target divides the firewalls attached to one device group, a child group
is generated for each set of firewalls that receive the same rules, and those
firewalls move into it. A device group on the fourth level, which can have no
child, is divided into groups on its own level instead. A generated group is
named after the group it comes from, with `-tf01`, `-tf02` and so on; a long
name is cut to stay within 31 characters.

A rule that reaches no firewall today (an "all but" target with nothing listed,
or a target that names only firewalls outside its group) stays where it is,
without its target and disabled. Nothing is deleted.

**The preview** comes first and saves nothing. It shows the rules and device
groups before and after, the deepest level, the estimated file size beside the
sizes Palo Alto states for a Panorama configuration, how many rules stay, move
and are copied, which firewalls change device group, and notices: HA pairs
whose members receive different rules and so end in different groups, rules
that will be disabled, rules whose hit counts and audit comments will not
follow them, rules that use a name a device group on their way defines again,
device groups with no firewall that receive rules, and access domains that name
a group from which groups are generated.

A file that cannot be made target-free is refused in the preview with each
reason: a target whose firewalls the file does not establish, such as one by
device tag; a target on a rule type Local does not know; a device-group tree
the file does not establish; a firewall listed in a form that cannot be moved;
a rule name that would be used twice along one chain of device groups, or is
already; and a result over 1,024 device groups or four levels, or with a
device-group name that is too long or repeats.

**The check** decides whether the generated copy is offered. It reads the
uploaded file and the generated file from the start, with code that shares
nothing with the code that made the change, and requires all of these:

| Check | What must hold |
|---|---|
| Reach | Which firewalls every rule reached is established from the uploaded file |
| No targets | No rule of any type has a target |
| Firewalls | Every firewall is in exactly one device group, its old one or a generated one |
| Rule lists | Every firewall gets the same rules in the same order, per rule type |
| Rules kept | No rule is lost, added or changed |
| Rule names | No rule name repeats along a chain of device groups |
| Identifiers | Every rule identifier is the original's and none is used twice |
| Tree | At most four levels below Shared, at most 1,024 device groups, names within 31 characters |
| Objects | Every object name has the same definition for every firewall |
| Rest of the file | Nothing else changed |

A copy that fails any of them is not offered and no working copy is kept. The
result lists the checks with their counts, the HA pairs with their device
groups before and after, and the device groups with no firewall whose rule
list for a firewall added later would differ from today's.

Downloads: the target-free Panorama XML, a workbook of the plan and the check,
and a proof ZIP with the plan, the check result and each firewall's rule list
before and after. The report **Target-free plan** (Excel, Text, PDF, CSV) is in
the same tab in every edition and describes the plan without generating
anything.

What the result is: equal rule lists in two files. It does not establish what
a firewall does, or that a Panorama loads the file. Load it into a lab Panorama
as the next step.

## Fixed

- **Check Point collector ZIPs in the Files view.** A collector ZIP was left
  out of the folder listing although it could be loaded. The listing and the
  loader now recognise a package the same way: a ZIP the loader takes is listed
  and can be chosen, and any other ZIP is listed as not loadable with the
  reason.
- **FortiGate NAT and Routing tables.** They showed no rows while the Summary
  counted NAT rules and routes. They now list them, a virtual IP resolves in
  rule detail, and tables longer than 200 rows have a pager.
- **Check Point CVE intelligence.** The first load after a start could be built
  before the intelligence had arrived, with no sign of it. The Risk & CVE view,
  the Compliance view and the Summary now say when scores and discovered CVEs
  are missing, and loading the file again includes them.
- **Files view after choosing a Source.** After a Source or Destination was set
  or cleared, the folder tree, the breadcrumb and the rows stopped answering
  until the page was loaded again. This was so since 1.8.4.
- The count beside the search field no longer stays from the previous view, and
  it reads "1 route", not "1 routes".

## ZIP files

Local now bounds what it reads from a ZIP wherever it opens one: the Files
view, the loaders, the editor's input, the evidence upload, the flow digest and
the cloud-convert bundle. A member can no longer expand beyond its declared
size or the archive's limits in memory, whatever its compression method.

Refused with a reason, in the Files view and on load alike: a folder entry that
holds data, a member with two names, names over 255 bytes, paths over 511 bytes
or 32 levels, more than 256 manifest files or 16 MiB of them in one archive,
ZIP64 archives, and data after the archive. A reason is at most 300 characters.
One bad archive no longer hides the rest of its folder.

A ZIP with one of these properties could load in 2.0.7.19 and does not load now.
Extract it and pack the folder again, with shorter names where a name is the
reason. The evidence upload takes stored and deflated members only. The flow
digest reads a log line of more than 65,536 characters in pieces.

## Changed from 2.0.7.19

- For an export that annotates its XML with attributes (for example
  `type="array"`), the Summary, the Rule targets view, the clean-ups, the editor
  and the single-firewall export now read rule targets that they held as unknown
  before. Inside a target no attribute is read but the name of an entry.
- A ZIP that the loader refuses is now shown in the Files view as not loadable
  with the reason; before, some were offered and failed on load, and Check
  Point collector ZIPs were not shown at all.

## Limits in this version

- A generated file has not been loaded into a Panorama, and nothing was run
  through Palo Alto's migration to Strata Cloud Manager. Not settled without a
  lab: what a load reads of the device-group tree and which identifier a new
  group needs, what a load does with a copied rule that has no identifier,
  whether a child group inherits reference templates and the master device
  (the generated group carries its parent's), and which definition an inherited
  rule uses on a firewall whose group defines a name again (the check assumes
  the firewall's own group decides, as it does when Panorama pushes).
- Rules that move or are copied lose their hit counts and audit comments. A
  moved rule keeps its identifier; a copy has none.
- The rule count grows with how the estate uses targets. On four real exports
  it stayed the same once, grew by 1% once, by 30% once, and more than doubled
  once (17,696 to 39,066), where targeted rules sit near the top of shared
  rulebases. That file grew from 112.5 MB to 168.3 MB. Palo Alto states 80 MB
  for a configuration in Panorama mode and 120 to 180 MB in management-only
  mode; the preview shows the estimate beside these before you generate.
- A device group with no firewall receives the pushed rules that carry no
  device list. A firewall added to such a group later can receive a different
  rule list than it would today; the result lists each such group.
- Where a rule targets one member of an HA pair, the two members end in
  different device groups, because they receive different rules. Strata Cloud
  Manager needs both members in one folder: decide on those rules first.
- A target by device tag, or by some virtual systems of a firewall that its
  device group lists whole, is refused in the preview.
- Generation needs the editor's limits raised for a large file, as the other
  clean-ups do (`NC_EDITOR_FILE_MIB`, `NC_EDITOR_INDEX_MIB`, `NC_API_MEMORY`).
  Planning, generating and checking the two exports of about 113 MB took under
  30 seconds and about 2 GiB outside the editor.
- An upload inside an API response other than a successful one with a single
  configuration can be previewed but not saved as a working copy; the preview
  says so.

## API and MCP

- `POST /api/editor/panorama-target-free` (Full edition): `preview` is true
  unless stated; generation needs the preview's `plan_sha256`. Its downloads
  are `cleaned.xml`, `report.xlsx` and `proof.zip` under
  `/api/editor/drafts/{draft}/panorama-target-free/`.
- `GET /api/pa/reports/target-free-plan.{xlsx|txt|pdf|csv}`.
- Local MCP tool `editor_panorama_target_free` (Full edition), with the same
  arguments and the same answer as the route.
- A Check Point session's `cp_risk` carries `intel_status` (`loaded`,
  `pending` or `unavailable`) and `intel_as_of`.

## Help

Help describes "Remove every rule target", how its result is checked and what
it does not establish, the new route, downloads, report and tool, and the
release row names this version's changes.

## Verification

The tests written for this version use synthetic configurations only.

Tests at this candidate's head: the host test list (135 files) gives 3,240
tests passed and 15 failed. The 15 fail on this machine because they need
private captures that are not in the repository, and they fail the same way on
2.0.7.19. A sixteenth test of that kind is now skipped unless it is asked for. The page tests, with the `jsdom` package installed outside the
repository, give 439 tests: 435 passed and 4 failed; the same 4 fail on
2.0.7.19. The Help check passes its 248 checks.

The plan, the generated file and the check were built by separate pieces of
work against one written contract and joined afterwards. On a synthetic estate
of 13 firewall contexts whose expected rule lists come from its own parameter
table, the generated file passes the check, a second reading of it by the
analysis of 2.0.7.19 gives every context the table's list, and a generated file
with a rule dropped, two rules exchanged, a target left in, an identifier
repeated or an object changed fails the check. Reviews ran the three together
on several thousand generated estates; none came out with a differing rule
list.

Compared on four real Panorama exports of 74, 137, 12 and 36 firewalls, read on
the developer's machine and not kept: each was planned, generated and checked,
all ten checks passed, and a second reading by the analysis of 2.0.7.19 found
no firewall context whose rule list differs (74,551, 111,834, 1,294 and 2,653
rules compared). These runs called the three parts directly, not through the
page.

Checked in Chrome on development builds of this version, with synthetic files:
the preview, generation with all ten checks passed, the HA pair table, the
three downloads, opening the working copy, the four fixes above and the Files
view fix; no page error in the console.

ZIP handling was reviewed twice with a security lens; each review wrote its
attacks as tests. Normal collector ZIPs of every platform in the test fixtures
load as before.

A small Check Point package packed on macOS with zip, ditto and bsdtar loads. A
ZIP that bsdtar writes to a pipe is refused: it is padded with zeros, which is
data after the archive.

Palo Alto's pages were read on 2026-12-23 for the device-group limits, the
order of evaluation, rule names and identifiers, target forms, the stated
configuration sizes and rule targeting in Strata Cloud Manager.

Not run: loading a generated XML into a Panorama, Palo Alto's migration tool
and any device; the real exports through the page; cloud jobs and cloud files;
ZIP files written by other tools and on Windows; the seven platform lanes,
upgrade and rollback, installer acceptance and Windows. This source candidate
does not establish public availability.
