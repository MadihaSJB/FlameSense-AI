# FlameSense AI – Functional Testing Record

## 1. Testing Overview

**Project:** FlameSense AI  
**Challenge:** NASA Space Apps Challenge 2026 – Flame in Freefall  
**Testing Type:** Functional Testing  
**Prototype:** Gradio-based research exploration dashboard

### Objective

To check whether the prototype's main features behave as expected, including keyword search, research-area filtering, data visualisation, programme comparison and research insights.

## 2. Functional Test Results

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC01 | Search for BASS | Relevant BASS record is displayed | BASS search completed successfully | PASS |
| TC02 | Search for SAFFIRE | Relevant SAFFIRE record is displayed | SAFFIRE search completed successfully | PASS |
| TC03 | Search for ACME | Relevant ACME record is displayed | ACME search completed successfully | PASS |
| TC04 | Apply Research Area filter | Results are filtered according to the selected research area | Research Area filter check completed successfully | PASS |
| TC05 | Verify dynamic result chart | Chart updates to reflect the filtered search results | Not yet recorded | PENDING |
| TC06 | Compare research programmes | Selected programme summaries are displayed for comparison | Not yet recorded | PENDING |
| TC07 | View programme-specific research insights | Relevant rule-based insights are displayed for the selected programme | Not yet recorded | PENDING |
| TC08 | Search for a term with no matching records | Clear zero-results feedback is displayed | Not yet recorded | PENDING |

## 3. Testing Summary

- Tests executed: 4
- Passed: 4
- Failed: 0
- Pending: 4

## 4. Observations

The initial functional checks confirmed that keyword searches for BASS, SAFFIRE and ACME work, and that the Research Area filter can be checked successfully.

Further testing is required to document the behaviour of the dynamic chart, programme comparison, research insights and zero-results handling.

## 5. Limitations

- Testing covers the current prototype and its limited catalogue of three manually curated programme-level records.
- Functional testing does not establish scientific accuracy or validate research conclusions.
- No machine-learning model performance testing has been conducted.

## 6. Test Status

**Current status:** Initial functional checks completed; further testing pending.

This record should be updated as additional tests are executed and their outcomes verified.
