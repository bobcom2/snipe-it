# Snipe-IT for BezearOps

This is a fork of [Snipe-IT](https://github.com/grokability/snipe-it) (AGPL-3.0), kept as the
reference for the asset management part of BezearOps (the security dashboard of the
[hestia-mailcraft](https://github.com/bobcom2/hestia-mailcraft) kit).

- `master`, `develop` and the `v*` tags are copies of the original, brought in daily by
  `.github/workflows/bzo-sync-upstream.yml`. Nothing is ever pushed to grokability/snipe-it.
- `bezearops` (started at v8.8.6) holds this note and the sync workflow.

What BezearOps takes from Snipe-IT, written anew for its own Python and PHP rather than copied:
check-out and check-in of devices (with acceptance), depreciation, audits and maintenance, and
asset labels with barcodes. Where a piece of Snipe-IT's code is ever reused, it keeps its
AGPL-3.0 licence and is marked here.
