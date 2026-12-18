# NetConverter Local 2.0.7.16

NetConverter — by ValeronLabs LLC

## Panorama Summary and sidebar counts

When you load a Panorama configuration, Local now counts all of it in one
pass. **Summary** shows the rule total with a line for each rule type, plus an
estate line: firewalls, device group and stack pairs, rules pinned to specific
firewalls, BGP and OSPF routers, VPN tunnels and IKE gateways. The router
figures count virtual and logical routers that run the protocol. Tunnels and
gateways are counted across all templates.

The sidebar shows counts for **Decryption**, **PBF**, **App overrides** and
**VPN tunnels**, and has two new entries: **QoS rules** and **IKE gateways**.
These six views list their entries, 200 per page. They are read-only and have
no column filters. The toolbar search and **CSV (this tab)** are turned off
while one of them is showing. While the Palo Alto inline editor is open, the
editor still owns Decryption, PBF, App overrides and VPN tunnels.

The security rule and NAT views now show a notice when they list fewer rules
than the configuration holds. This still happens for rules in the shared
scope, so treat those two views as incomplete for shared rules.

BGP and OSPF are reported for a router only when the protocol is enabled.

Two new API routes serve these figures: `GET /api/pa/census` and
`GET /api/pa/census/rows`.

## Quieter container log

At the default level the container log no longer prints names from the loaded
configuration. Set `NETCONVERTER_LOG_LEVEL=DEBUG` to turn the detail back on.
`docker-compose.yml` and `docker-compose.release.yml` both pass this setting
to the API container.

## Help

Help once again says that an FMC review upload does not start a migration job.

## Partner tool, off by default: Panorama to SCM estimator

Set `NETCONVERTER_PARTNER_TOOLS=true` to turn on **SCM estimator (Excel)** in the
Device-groups / Devices view. The button downloads the workbook.
`GET /api/pa/scm-estimator.xlsx` serves the workbook, `.json` returns the same
estimate as data, and a local MCP tool offers it too.
Without the setting the button is absent, the routes return 403 and the MCP
tool is not listed.

The workbook has these sheets: Summary, Inputs, Effort (live formulas),
Readiness, Firewalls, Device groups and Assumptions. Readiness holds 21 checks,
each citing the Palo Alto Networks page and the date it was read. The day
figures are starting values for you to calibrate, not quotes. Palo Alto's pages
disagree on multi-vsys support; the checklist treats it as a blocker and says
so.

The census also counts overridden intrazone and interzone default security
rules. The count appears in `GET /api/pa/census` and, when there are any, on
the workbook's Summary sheet; the Readiness sheet treats them as a blocker.

Firewall configuration files beside the Panorama are counted when they belong
to a firewall the Panorama manages and their serial is inside the file or in
the file name (`<name>_<serial>.xml`). The estimator says how many were
identified by file name.

## Verification

Automated tests use synthetic configurations only. They cover the Panorama
counts, the new views and notices, the log change, the partner-tool switch and
the workbook contents.

Not verified: installer acceptance on any platform; `scripts/test-runtime.sh`
on a candidate image; recalculation of the workbook in a spreadsheet
application; migration to a target device. Platforms other than Panorama were
not re-tested for this version. The security and NAT views still list fewer
rules than the configuration holds for shared rules. This source candidate does
not establish public availability.
