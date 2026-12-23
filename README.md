# NetConverter Local

**Collect, inspect and prepare firewall configurations on your own network.**

NetConverter Local is an on-site Docker appliance from [NetConverter](https://netconverter.ai), by **ValeronLabs LLC**. It brings supported configuration files and collector captures into a local workspace for device review, basic audits and migration preparation.

## Contact us

Interested in evaluating NetConverter Local, planning a migration or discussing your environment?

- **Email:** [contact@netconverter.ai](mailto:contact@netconverter.ai)
- **Discuss your project:** [Contact NetConverter](https://netconverter.ai/engage.html)
- **Product preview and availability:** [NetConverter Local](https://netconverter.ai/local.html)

Tell us your source and target platforms, software versions, approximate device count and intended workflow so we can confirm the appropriate evaluation scope.

## What you can do

For supported platforms and captures:

- Import configuration files and collector archives.
- Review individual firewalls, policies, objects and network configuration.
- Inspect captured FMC NAT policies, security group tags and device-attached VPN records.
- Run basic local assessments, review object dependencies and investigate potential cleanup opportunities.
- Export device reports and handoff packages containing captured configuration and object data.
- Explicitly submit supported packages to the hosted NetConverter service for migration, further analysis, validation and optimization.

Coverage depends on the platform, collector version and evidence captured. Missing capture data remains a gap; an unused-object finding is a review candidate, not an instruction to delete it. Hosted operations require connectivity and an enabled account.

## Availability and installation

**NetConverter Local is currently an evaluation preview.** Contact us for the current evaluation package and installation guidance.

This public repository currently provides product and contact information. A public Docker installation bundle is not yet available here. The distribution is intended to use prebuilt Docker images; the private application and translation engine source are not published in this repository.

See the [availability page](https://netconverter.ai/local.html#availability) for current status and scope.

Latest documented private preview: **2.0.7.20** — [Local release notes](RELEASE-NOTES-2.0.7.20.md), including [2.0.7.19 Panorama scoping reports](RELEASE-NOTES-2.0.7.19.md), [2.0.7.18 Panorama editing](RELEASE-NOTES-2.0.7.18.md), [2.0.7.17 rule targets](RELEASE-NOTES-2.0.7.17.md), [2.0.7.16 Panorama counts](RELEASE-NOTES-2.0.7.16.md), [2.0.7.15 single-firewall FMC packages](RELEASE-NOTES-2.0.7.15.md), [2.0.7.14 security profiles](RELEASE-NOTES-2.0.7.14.md), [2.0.7.13 Summary correction](RELEASE-NOTES-2.0.7.13.md), [2.0.7.12 capture handling](RELEASE-NOTES-2.0.7.12.md) and [2.0.7.11 estate reporting](RELEASE-NOTES-2.0.7.11.md). These notes do not announce a public installer or target-device migration acceptance.

## Resources

- [NetConverter website](https://netconverter.ai)
- [Documentation](https://netconverter.ai/docs/index.html)
- [Release notes](https://netconverter.ai/docs/release-notes.html)
- [Public collector scripts](https://github.com/valeronlabs/netconverter-collectors)

© 2026 ValeronLabs LLC.
