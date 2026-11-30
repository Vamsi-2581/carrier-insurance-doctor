# Changelog

## 1.0.0 - 2026-11-30

Initial release.

* Carrier insurance certificates audit over a carrier
  insurance list CSV: liability below the FMCSA floor for
  the operation type (general 750,000, hazmat 1,000,000,
  hazmat-high 5,000,000), cargo below the broker standard
  of 100,000 per load, policies already expired, policies
  expiring soon, carriers with liability cover but no
  cargo certificate at all, duplicate certificates for
  the same carrier and coverage, cancelled or pending
  certificates, and bad data.
* Per-carrier coverage table with the highest liability
  and cargo limits on file, the earliest expiry date, and
  a verdict per carrier (HOLD on any error, CAUTION on
  warnings only, PASS when clean), sorted by carrier
  name, with Decimal money math on the coverage limits.
* Tunable floors: --min-liability (default 750000, raises
  the floor above the FMCSA tier, never below it),
  --min-cargo (default 100000), --hazmat (applies the
  1,000,000 hazmat floor to every certificate), and
  --expiry-days (default 30).
* Operation type from the operation_type column, or from
  a hazmat column when it is absent (yes means hazmat,
  high means hazmat-high); an unrecognised value warns
  and is checked at the general floor.
* Data quality checks: duplicate certificate ids,
  malformed rows, invalid or missing dates, impossible
  policy dates (effective after expiry), invalid or
  missing coverage limits, negative amounts, and missing
  carrier, MC number, policy type, insurer, or
  certificate file reference.
* Defensive date parsing (ISO 8601 with or without a
  timezone, plus common day/month/year forms); a bad row
  is reported as a finding and never crashes the run.
  UTF-8 BOM headers and extra columns handled.
* Findings carry a certificate id, a rule name, a severity
  (error or warning), and a message; errors and warnings
  are counted in the summary.
* Text and --json output, --out file output,
  --expiry-days, --min-liability, --min-cargo, --hazmat,
  and --as-of thresholds, and a --check CI gate that
  exits 1 on errors (and on warnings with --strict).
* Zero dependencies, Python 3.9 or newer.
