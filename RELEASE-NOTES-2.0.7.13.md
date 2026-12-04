# NetConverter Local 2.0.7.13 — Summary interface counts

NetConverter — by ValeronLabs LLC

FMC Summary now displays captured interface counts when topology is unavailable. FortiManager Summary uses its network inventory instead of Check Point metadata. An explicit topology count, including zero, remains authoritative.

This private evaluation revision includes [2.0.7.12](RELEASE-NOTES-2.0.7.12.md) and its estate reporting improvements. Capture scope, source data, collectors and migration readiness are unchanged.

Five focused synthetic tests passed. Mac Docker API/UI startup, runtime integrity, saved-workspace preservation, and synthetic upgrade/rollback with Undo were verified. The corrected FMC count was also checked in the installed browser view.

Native Windows, both-architecture packages, live collection and target-device migration acceptance remain separate qualification work. No public installer or new customer image download is announced.
