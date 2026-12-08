# CCNA preparation records

Maintain `progress.json` as a consistent longitudinal study dataset for a future portfolio case study. This repository is public; record only approved aggregate results and topic labels, never private conversation links, actual exam items, or personal secrets. No website routes or publication changes are included.

## Daily recording standard (schema version 2)

Every session uses the same fields:

- `week`, `day`, `date`, `status`: session identification and completion.
- `planned_minutes`, `elapsed_minutes`, `elapsed_estimated`: planned and elapsed session time; elapsed time is not necessarily active study time.
- `blocks_planned`, `blocks_completed`: planned and completed study blocks.
- `retention`, `subnetting`, `cumulative`: assessment results, each containing `correct`, `total`, and `first_attempt` (true when verified, null when unknown; false for known non-first-attempt results). Derive percentages from counts.
- `lab_completed`: whether practical exercises were completed; qualifications belong in notes.
- `notes`: concise summary of material studied, knowledge gaps, remediation, lab independence, relevant limitations, and next-session priorities when useful.

Use null for unknown or unavailable measurements. Keep the original first-attempt result where known and record any revision in notes. Do not add per-question records, detailed topic breakdowns, separate flashcard statistics, or new daily fields for incidental activities. Day 1 is provisional; Day 2 retention includes an accepted revision. Elapsed times for Days 2 and 3 are estimates. The initial diagnostic remains separate from daily assessments. Earlier granular records remain in Git history.

## Future article

After certification, verify the result and review publication scope. Develop a case study covering baseline, study methodology, retention, subnetting, practical labs, cumulative assessment trends, study investment, exam outcome and lessons learned. Compare like-for-like assessments where possible and disclose small samples and missing measurements. Export approved aggregate records as CSV and generate charts from the same dataset. Do not publish proprietary exam questions or imply internal targets are official passing criteria.
