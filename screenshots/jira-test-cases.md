# Jira Test Cases — Trello API Testing

## Overview

This document summarizes the test scenarios prepared for the Trello REST API testing project and managed in Jira.

The scenarios cover positive and negative testing of card management, comments, authentication, and API response validation.

## Test Case Coverage

| Test Case ID | Test Scenario | Expected Result |
|---|---|---|
| TC-01 | Retrieve an existing card | API returns HTTP 200 and card details |
| TC-02 | Retrieve a card using an invalid ID | API returns an appropriate error response |
| TC-03 | Update an existing card | Card data is updated successfully |
| TC-04 | Move a card to another list | Card is assigned to the specified list |
| TC-05 | Add a comment to a card | Comment is created successfully |
| TC-06 | Retrieve card comments | API returns the card comments |
| TC-07 | Delete a comment | Comment is deleted successfully |
| TC-08 | Delete a card | Card is deleted successfully |
| TC-09 | Send a request with invalid authentication credentials | API rejects the request |
| TC-10 | Update a card with an empty name | API behavior is documented in BUG-01 |

## Evidence

The following screenshots are available in this directory:

- `Jira_example_TC.png` — example of a test case in Jira.
- `Jira_full_TC.png` — additional view of the Jira test cases.

## Notes

This is an educational QA project. Test documentation was prepared with AI assistance. The author reviewed the scenarios and performed the testing activities.

The expected results should be evaluated against the applicable product requirements.
