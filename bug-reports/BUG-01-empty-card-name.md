# BUG-01: Trello API accepts an empty card name

## Bug Information

| Field | Value |
|---|---|
| Bug ID | BUG-01 |
| Title | API accepts an empty card name when updating an existing card |
| Module | Trello Cards API |
| Endpoint | `PUT /1/cards/{id}` |
| Severity | Medium |
| Priority | Medium |
| Status | New |

## Preconditions

- An existing Trello test card is available.
- A valid Trello API key and token are configured in Postman.
- The card ID is known.

## Steps to Reproduce

1. Open Postman.
2. Create a `PUT` request to `/1/cards/{id}`.
3. Specify a valid card ID.
4. Provide valid API credentials.
5. Add the `name` parameter with an empty value.
6. Send the request.
7. Check the HTTP response and the card on the Trello board.

## Expected Result

If empty card names are prohibited by the applicable product requirements, the API should return a validation error and preserve the existing card name.

## Actual Result

- The API returns `200 OK`.
- The response contains an empty `name` value.
- The card is displayed on the Trello board without a title.

## Test Data

| Parameter | Value |
|---|---|
| HTTP Method | PUT |
| Parameter | `name` |
| Parameter Value | Empty string |
| HTTP Response | `200 OK` |

## Environment

| Component | Details |
|---|---|
| API | Trello REST API |
| Testing Tool | Postman |
| Application | Trello Web |

## Attachments

- Postman response screenshot.
- Trello board screenshot showing the card without a title.

## Notes

The observed behavior requires further review against the applicable product requirements.

The issue is documented as a potential defect because the expected validation behavior has not yet been confirmed against an official requirement.

