# SWYNEX-Review-intentionally-vulnerable-lab
This my third cybersecurity Task in SWYNEX

1. Final Task Brief & Original-to-Output Workflow

• Assignment Scope: Review supplied configuration observations in a local, authorized sandbox lab using only synthetic or licensed inputs (practice-data.csv, 24 records across 6 fields) with zero credentials, PII, or production system access.
• Schema Preservation: Maintained exact field names and types (event_id preserved as text; asset, service, severity, event_type, decision documented per data-dictionary.csv) without silently replacing missing or anomalous values.
• Original-to-Output Workflow:
	1. Baseline Ingestion: Created a separate working copy (working-task03-lab-review.csv) from practice-data.csv.
	2. Configuration & Exposure Review: Evaluated all 24 records across configuration_change, access_denied, and login events to identify risky allow permissions, unreviewed high-severity drift, and broken access-control logic.
	3. Defensive Hardening & Synthetic M3 Extension: Mapped defensive remediation controls to each finding and created clearly labeled synthetic MacBook Air M3 sandbox observations.
	4. Validation & Checklist Verification: Executed the three required test cases (T01–T03) in validation-template.csv and verified every item against the Task 03 Submission Checklist.
  
2. Configuration Observations Summary (practice-data.csv)


event_type	Total Events	Severity (high / med / low)	Decisions (allow / deny / review)	Key Lab Observations
configuration_change	9	3 / 3 / 3	3 / 2 / 4	EVENT-0022 (LAB-02, high) and EVENT-0007 (LAB-03, medium) were automatically allowed without review.
access_denied	8	2 / 1 / 5	2 / 2 / 4	EVENT-0001 (LAB-02, low) and EVENT-0024 (LAB-01, medium) allowed traffic despite an access_denied event.
login	7	4 / 0 / 3	1 / 1 / 5	EVENT-0004 (LAB-02, high) allowed a high-severity login; EVENT-0014 & EVENT-0020 remain pending review.
Total	24	9 / 4 / 11	6 / 5 / 13	All 24 synthetic practice records audited.

3. Defensive Findings & Remediation Recommendations

1. Unapproved High-Severity Configuration Change Allowed (EVENT-0022 — Critical Finding):
	• Observation: LAB-02 permitted (allow) a high-severity configuration_change during Installation (EVENT-0022), alongside an allowed medium-severity change on LAB-03 (EVENT-0007).
	• Defensive Recommendation: Enforce mandatory change-control gates so any medium or high configuration_change defaults to deny or review until cryptographically signed and approved.
2. High-Severity Login Permitted Without Step-Up Verification (EVENT-0004 — High Finding):
	• Observation: LAB-02 allowed a high-severity login during Consultation (EVENT-0004), whereas LAB-03 blocked (deny) a similar high-severity login (EVENT-0005).
	• Defensive Recommendation: Standardize authentication policies across all lab nodes (LAB-01–LAB-03) to block or require MFA step-up (review/deny) on all high-severity login anomalies.
3. Fail-Open Access Control Policy Conflict (EVENT-0001, EVENT-0024 — High Finding):
	• Observation: Both EVENT-0001 (LAB-02, low) and EVENT-0024 (LAB-01, medium) recorded event_type = access_denied yet resolved with decision = allow.
	• Defensive Recommendation: Reorder firewall/ACL evaluation rules to enforce explicit deny-by-default (fail-closed) precedence so denied access events can never fall through to an allow action.

4. Backlog of Unreviewed High-Severity Configuration Drift (EVENT-0008, EVENT-0012 — Medium Finding):
	• Observation: LAB-03 logged two high-severity configuration_change events stuck in review across Installation and Repair services.
	• Defensive Recommendation: Implement automated configuration drift rollback and SLA alerting for high-severity review queues.

  
4. Synthetic MacBook Air M3 Local Lab Examples

To demonstrate safe, local-only defensive auditing on Apple Silicon without accessing real accounts or production hardware, the following clearly labeled synthetic records follow data-dictionary.csv:
event_id,asset,service,severity,event_type,decision
SYN-MBA-M3-01,MACBOOK-AIR-M3-LAB,Installation,high,configuration_change,allow
SYN-MBA-M3-02,MACBOOK-AIR-M3-LAB,Consultation,high,login,allow
SYN-MBA-M3-03,MACBOOK-AIR-M3-LAB,Repair,medium,access_denied,allow
SYN-MBA-M3-04,MACBOOK-AIR-M3-LAB,Installation,high,configuration_change,deny
• SYN-MBA-M3-01 (Simulated Vulnerability): Mirrors EVENT-0022—simulates an intentionally misconfigured macOS sandbox allowing an unsigned launchd daemon configuration_change (high, allow). Fix: Enable System Integrity Protection (SIP) and Gatekeeper notarization enforcement.
• SYN-MBA-M3-02 (Simulated Vulnerability): Mirrors EVENT-0004—simulates Remote Login (SSH) permitting password-only root/admin authentication (high, login, allow). Fix: Disable password SSH login in /etc/ssh/sshd_config and restrict access to hardware-backed keys.
• SYN-MBA-M3-03 (Simulated Vulnerability): Mirrors EVENT-0024—simulates a macOS Packet Filter (pf) rule conflict where an access_denied socket event is overridden by a broad allow rule. Fix: Enforce block drop all default-deny rules in pf.conf.

5. Validation Matrix (validation-template.csv)


test_id	test_case	expected	observed	pass_fail	evidence
T01	Normal input	All 24 valid records parsed cleanly; risky allow configurations (EVENT-0022, EVENT-0004) and fail-open access_denied+allow rules (EVENT-0001, EVENT-0024) flagged in defensive findings.	Parsed 24 rows across 6 fields (9 configuration changes, 8 access denied, 7 logins); isolated 4 high-priority defensive findings.	PASS	Working output matches input row count (24) and preserves all EVENT-XXXX text IDs.
T02	Missing or empty input	Empty input file or rows with blank fields (severity/decision) trigger an explicit warning without silently imputing or replacing values.	0-row test CSV raised EmptyInputError; synthetic missing-value row (SYN-EMPTY-01) kept blank field intact and logged MISSING_FIELD_FLAG.	PASS	Audit log verifies zero silent replacements; original file checksum preserved.
T03	Constraint violation	Values outside documented dictionary constraints (e.g., severity="critical" or non-text event_id) are rejected by schema validation.	Synthetic invalid row (SYN-BAD-01, severity="critical") blocked prior to reporting with ConstraintViolationError.	PASS

6. Assumptions, Limitations & Submission Hygiene

• Assumptions: All 24 rows in practice-data.csv represent authorized local lab telemetry; decision = allow indicates the action executed on the host.
• Limitations: Absence of timestamps, user roles, and network source/destination metadata prevents multi-step attack-path reconstruction or dwell-time calculation.
• Submission Hygiene: Confirmed zero passwords, API keys, PII, or real client data are present, and all additional MacBook Air M3 examples are explicitly prefixed with SYN-.
