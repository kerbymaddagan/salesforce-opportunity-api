# MuleSoft Salesforce Opportunity API

### Made By Kerby Maddagan

Created: March 16, 2026 – March 25, 2026

---

## Overview

In this project, I built a MuleSoft application that integrates with Salesforce to manage Opportunity records.

The goal of this case study was to create a REST API that can perform basic CRUD operations (Search, Read, Create, Update, Delete) using MuleSoft and connect it to Salesforce securely.

Instead of using the default Salesforce Id, I used a custom field called `Opportunity_Number__c` as the main identifier for all operations.

I also implemented **OAuth JWT authentication**, which allows the application to connect to Salesforce without requiring manual login. This means the integration works server-to-server securely.

---

## What this API does

This API allows me to:

* Search opportunities by name with optional sorting
* Retrieve a specific opportunity using its number
* Create a new opportunity with validations
* Update an existing opportunity
* Delete an opportunity

---

## Key Features / Implementation Notes

* I used `Opportunity_Number__c` as a unique external identifier for all operations
* I implemented input validation for Create and Update requests
* I handled errors properly (e.g., returning 404 when a record is not found)
* I structured logs to track request flow (start/end logs)
* I used DataWeave to transform responses into clean JSON format

---

## Endpoints

---

### 1. Search Opportunities

**GET** `/api/opportunities`

This endpoint allows me to search for opportunities based on their name and optionally sort the results.

I implemented the search functionality so that I can filter opportunities using the `searchTerm` parameter. This searches based on the Opportunity Name in Salesforce.

I also added optional sorting functionality using:

* `sortField` – this lets me choose which field to sort by (for example: closeDate, name, amount)
* `sortOrder` – this determines whether the results are sorted in ascending (ASC) or descending (DESC) order

This means I can control both what results I see and how they are ordered.

---

### Query Params:

* `searchTerm` (required) – filters opportunities by Name
* `sortField` (optional) – field to sort by
* `sortOrder` (optional: ASC or DESC)

---

### Sample Postman (GET)

```
http://localhost:8081/api/opportunities?searchTerm=test&sortField=closeDate&sortOrder=ASC
```

---

### Response Example

```json
[
  {
    "id": "006...",
    "opportunityNumber": "48",
    "name": "Test Opportunity",
    "closeDate": "25-03-2026",
    "lastModifiedDate": "2026-03-24T10:00:00Z",
    "stageName": "Prospecting",
    "probability": 50,
    "amount": 1000
  }
]
```

---

### 2. Read Opportunity

**GET** `/api/opportunities/{number}`

This endpoint retrieves a single opportunity using `Opportunity_Number__c`.

In my current dataset, the available opportunity numbers range roughly from 1 to 60+.

If I try to retrieve a number that does not exist (for example: 999), the API will return an error.

This is handled using a Choice router and Raise Error, so instead of returning a successful response, it correctly returns a **404 Not Found** error.

---

### Sample Postman (GET)

```
http://localhost:8081/api/opportunities/48
```

---

### Error Example (Not Found)

```json
{
  "successful": false,
  "message": "Opportunity not found"
}
```

This error occurs when the provided `Opportunity_Number__c` does not exist in Salesforce.

Status Code:

```
404 Not Found
```

---

### 3. Create Opportunity

**POST** `/api/opportunities`

This endpoint creates a new opportunity in Salesforce.

---

### Sample Postman (POST)

```
http://localhost:8081/api/opportunities
```

---

### Request Body

```json
{
  "name": "New Opportunity",
  "closeDate": "25-03-2026",
  "stageName": "Prospecting",
  "probability": 50,
  "amount": 1000
}
```

---

### Validations Implemented

Before creating the record, I validate the input:

* Amount must be greater than or equal to 0
* Probability must be between 0 and 100
* StageName must match one of the following Salesforce stages:

  * Prospecting
  * Qualification
  * Needs Analysis
  * Value Proposition
  * Id. Decision Makers
  * Perception Analysis
  * Proposal/Price Quote
  * Negotiation/Review
  * Closed Won
  * Closed Lost
* CloseDate must follow `dd-MM-yyyy` format

I also convert the date into Salesforce format before sending it.

If any of the validation rules fail, the API will return a **400 Bad Request** error and will not create the record in Salesforce.

---

### Response

Returns the generated `Opportunity_Number__c`.

---

### 4. Update Opportunity

**PUT** `/api/opportunities/{number}`

This endpoint updates an existing opportunity.

---

### Sample Postman (PUT)

```
http://localhost:8081/api/opportunities/33
```

---

### Request Body

```json
{
  "opportunityNumber": "33",
  "name": "Updated Opportunity",
  "closeDate": "25-03-2026",
  "stageName": "Qualification",
  "probability": 60,
  "amount": 2000
}
```

---

### Notes

* I locate the record using `Opportunity_Number__c`
* I apply the same validations as in Create
* I update the record in Salesforce and return a confirmation message

If the opportunity number does not exist, the API will return a **404 Not Found** error.

If the input is invalid (for example: negative amount or invalid probability), the API will return a **400 Bad Request** error.

---

### 5. Delete Opportunity

**DELETE** `/api/opportunities/{number}`

This endpoint deletes an opportunity using `Opportunity_Number__c`.

---

### Sample Postman (DELETE)

```
http://localhost:8081/api/opportunities/48
```

---

### Response Example

```json
{
  "message": "Opportunity deleted successfully"
}
```

If I try to delete a number that does not exist, the API will return:

```json
{
  "successful": false,
  "message": "Opportunity not found"
}
```

Status:

```
404 Not Found
```

This is handled using a validation step before calling Salesforce delete.

---

## Error Handling

I implemented structured error handling across all endpoints.

The API returns appropriate HTTP status codes depending on the situation:

* **400 Bad Request** → invalid input (validation errors)
* **404 Not Found** → record does not exist
* **500 Internal Server Error** → unexpected system errors

I used:

* Choice routers for validation
* Raise Error components for triggering errors
* Global error handler to format responses consistently

This ensures that the API provides clear and meaningful error messages to the client.

---

## Authentication

For this project, I used **Salesforce OAuth JWT authentication**.

Instead of using username/password login every time, I configured:

* A Salesforce Connected App
* A certificate (keystore)
* A consumer key
* A principal (Salesforce user)

This allows MuleSoft to authenticate automatically without user interaction.

---

## How to Run

1. Open the project in Anypoint Studio
2. Configure Salesforce JWT credentials (keystore, alias, consumer key, username)
3. Run the application
4. Use Postman to test the endpoints

---

## Deployment

I deployed this application to **CloudHub 2.0** using Anypoint Runtime Manager.

---

## Final Notes

This project helped me understand:

* How MuleSoft integrates with external systems like Salesforce
* How to use JWT authentication for secure API communication
* How to implement validation and error handling properly
* How to design clean and structured APIs

---
