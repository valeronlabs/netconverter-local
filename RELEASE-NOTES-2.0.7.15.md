# NetConverter Local 2.0.7.15

NetConverter — by ValeronLabs LLC

## Prepare one Cisco FMC firewall

Select a firewall in Managed Devices and check its domain, device ID and policy
assignments. **NetConverter ZIP** saves its configuration and review evidence
without generating reports. Large captures can take several minutes to render
as a **Full review ZIP**, which also includes Excel, PDF and diagrams. Local
shows progress and blocks duplicate requests while it prepares a package.

Both ZIPs retain the selected native records, scope, coverage, analysis, changes
and file hashes. They include the **full captured domain object catalog**,
including objects unrelated to this firewall. Review the catalog before sharing.

**Send to server** prepares the report-free ZIP. Review the contents and
destination, then confirm to upload to My Files / Import. Uploading does not
start migration. Run **Analyze / prescan** on the selected-device ZIP and review
the findings before starting a migration job.

## Verification

Offline tests covered synthetic multi-device captures, selected rule order,
ZIP integrity, reopening the same revision and rejecting stale requests.
Server upload, target-device validation and installer acceptance require
separate checks. This source candidate does not establish public availability.
