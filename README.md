# n8n REST API CRUD Assessment

## Topic
**Topic 2 – n8n LMS Assessment: Making Your First API Calls**

## Overview
This project demonstrates REST API operations using **Postman** and **n8n HTTP Request nodes**. The workflow covers GET, POST, PUT, PATCH, and DELETE requests, including query parameters, custom headers, JSON request bodies, response validation, and execution results.

## API Used
JSONPlaceholder public mock REST API:
`https://jsonplaceholder.typicode.com/posts`

## Operations Demonstrated

| Method | Endpoint | Purpose | Result |
|---|---|---|---|
| GET | `/posts` | Retrieve posts | 200 OK |
| POST | `/posts` | Create a post | 201 Created |
| PUT | `/posts/1` | Update a complete post | 200 OK |
| PATCH | `/posts/1` | Partially update a post | 200 OK |
| DELETE | `/posts/1` | Delete a post | 200 OK |

## GET Configuration
Query parameters:
- `limit=5`
- `userId=1`

Custom header:
- `X-Assessment: n8n-REST-API`

The response is configured as JSON.

## POST JSON Body
```json
{
  "title": "N8N API Assessment",
  "body": "Testing POST request using n8n",
  "userId": 1
}
```

## PUT JSON Body
```json
{
  "id": 1,
  "title": "Updated N8N Assessment",
  "body": "Testing PUT request using n8n",
  "userId": 1
}
```

## PATCH JSON Body
```json
{
  "title": "PATCH Updated Title"
}
```

## n8n Workflow
The workflow contains a Manual Trigger connected to separate HTTP Request nodes for GET, POST, PUT, PATCH, and DELETE operations.

## Validation
- GET executed successfully
- POST executed successfully
- PUT executed successfully
- PATCH executed successfully
- DELETE executed successfully
- Query parameters configured
- Custom header configured
- JSON request bodies configured
- HTTP responses/statuses verified
- n8n workflow executed against the real public API

## Files
- `LMS REST API GET Demo.json` – exported n8n workflow
- `LMS_REST_API_Assessment_Documentation.pdf` – supporting documentation
- `LMS_REST_API_Demo_Evidence.pdf` – screenshots/evidence

## Demo
A Loom walkthrough demonstrates the Postman API requests and the n8n workflow execution.

## Notes
JSONPlaceholder is a mock API for testing. Changes may not persist server-side. The purpose of this assessment is to demonstrate correct REST API request configuration and response handling.
