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

The Postman collection contains API requests for:

| Request | HTTP Method | Purpose |
|---|---|---|
| BUG-01 - Update card with empty name | PUT | Check API behavior when an empty card name is submitted |
| Update card list | PUT | Verify that a card can be moved to another list |

Automated tests validate HTTP status codes, response data, card identifiers, and list assignment.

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
│   ├── board-before-after/
│   ├── bug-reports/
│   ├── Jira_example_TC.png
│   ├── Jira_full_TC.png
│   ├── jira-test-cases.md
│   └── postman.png
│
└── README.md
```

## Environment Configuration

The project uses Postman environment variables:

| Variable | Description |
|---|---|
| `URL` | Trello API base URL |
| `key` | Trello API key |
| `token` | Trello API token |
| `emptyNameCardId` | ID of the test card used for BUG-01 |
| `moveCardId` | ID of the card used for the list update test |
| `listId` | Destination list ID |

The environment template does not contain real authentication credentials.

## How to Run

1. Download or clone this repository.
2. Import `trello_api-testing.json` into Postman.
3. Import `trello_environment.json` as a Postman environment.
4. Configure your own API key and token
