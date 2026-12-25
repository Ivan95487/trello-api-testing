# Trello API Testing

Educational QA project focused on testing the Trello REST API using Postman and Jira.

## Project Overview

The purpose of this project is to practice software testing principles through testing the Trello REST API.

The project includes API request execution, response validation, test case design, exploratory testing, and bug reporting.

## Tools and Technologies

- **Postman** — API request execution and automated response validation.
- **Trello REST API** — system under test.
- **Jira / Xray** — test case management and defect documentation.
- **GitHub** — version control and project documentation.
- **JSON** — API request and response data format.

## Scope of Testing

The project covers the following testing areas:

- Retrieving card information.
- Creating and updating cards.
- Moving cards between lists.
- Working with card comments.
- Deleting comments.
- HTTP status code validation.
- JSON response structure and data validation.
- Negative testing and invalid input handling.
- Authentication error handling.

## Postman Collection

The Postman collection currently contains the following requests:

| Request | HTTP Method | Purpose |
|---|---|---|
| BUG-01 - Update card with empty name | PUT | Check API behavior when an empty card name is submitted |
| Update card list | PUT | Verify that a card can be moved to another list |

Automated tests validate HTTP status codes, response data, card identifiers, and list assignment.

## Test Documentation

Test scenarios are documented in Jira and summarized in:

- `screenshots/jira-test-cases.md` — overview of test case coverage.
- `screenshots/Jira_example_TC.png` — example of a Jira test case.
- `screenshots/Jira_full_TC.png` — additional Jira test case evidence.

## Bug Reporting

The project includes a documented issue:

- **BUG-01** — Trello API accepts an empty card name when updating an existing card.

The full report is available in `bug-reports/BUG-01-empty-card-name.md`.

Screenshots documenting the observed behavior are stored in `screenshots/bug-reports/`.

## Project Structure

```text
trello-api-testing/
│
├── postman/
│   ├── trello_api-testing.json
│   └── trello_environment.json
│
├── bug-reports/
│   └── BUG-01-empty-card-name.md
│
├── screenshots/
│  
