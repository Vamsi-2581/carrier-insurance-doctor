# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a per-insurer summary table

Title: Show a per-insurer summary after the per-carrier table

Description: Add a second table after the per-carrier
coverage table, one row per insurer (insurer,
certificates, expired, below minimum), so a broker can
see which insurers keep writing underinsured or expired
certificates. Certificates with no insurer are grouped
under `(no insurer)`.

Difficulty: Easy

Acceptance criteria: the table appears with the correct rows
for the sample file (Great West Casualty: 25 certificates,
0 expired, 0 below minimum; Progressive Commercial: 4, 0,
2 below minimum; Travelers: 2, 0, 0; Northland Insurance:
2, 2 expired, 0; OOIDA: 2, 0, 0; Liberty Mutual: 2, 0, 1
below minimum; Canal Insurance: 2, 1 expired, 0; (no
insurer): 1, 0, 0); JSON output is unchanged; a test
checks the table rows.

## 2. Add a largest coverage gaps table

Title: Show the largest coverage shortfalls

Description: After the per-carrier coverage table, print a
short table of the certificates furthest below their floor
(certificate id, carrier, policy type, limit, floor,
shortfall), sorted by shortfall descending, so a broker
can see at a glance which gaps to chase first.
Certificates at or above their floor are excluded. Ties
should break by certificate id.

Difficulty: Easy

Acceptance criteria: the table appears in text output with
the correct rows for the sample file (C-112 first at a
$4,250,000.00 shortfall, $750,000.00 against the
$5,000,000.00 hazmat-high floor, then C-103 at $250,000.00,
$500,000.00 against $750,000.00, and C-104 at $50,000.00,
$50,000.00 against $100,000.00); JSON output is unchanged;
a test checks the table rows.

## 3. Add a carrier filter flag

Title: Let brokers audit only one carrier

Description: A broker checking one carrier before tendering
a load does not care about the rest of the list. Add a
--carrier flag that only audits certificates for the given
carrier (case-insensitive), so one carrier can be checked
on its own. When the flag is absent, the current behavior
stays: every certificate is audited.

Difficulty: Easy

Acceptance criteria: with --carrier "Blue Ridge Freight"
the sample file audits 3 certificates (C-101, C-102,
C-118) with 1 finding (1 error: C-118
duplicate-certificate); a test covers the filter and the
case-insensitive match; README documents the flag.

## 4. Report the carrier with the most findings in the summary

Title: Print the carrier with the most findings

Description: Add one line to the text summary naming the
carrier with the most findings (carrier, finding count),
so a broker can act on the worst case without reading
every finding. When there are no findings, the line is
omitted.

Difficulty: Easy

Acceptance criteria: the line appears for the sample file
naming Bad Data Carrier with 5 findings; it is omitted
for the clean file; JSON output is unchanged; a test
checks both cases.
