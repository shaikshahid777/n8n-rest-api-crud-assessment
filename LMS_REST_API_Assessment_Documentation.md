# LMS REST API Assessment Documentation

## Assessment
Topic 2 – n8n LMS Assessment: Making Your First API Calls

## Objective
Demonstrate REST API requests using GET, POST, PUT, PATCH, and DELETE in Postman and n8n, including query parameters, headers, JSON payloads, response status codes, JSON responses, and execution validation.

## API
JSONPlaceholder: `https://jsonplaceholder.typicode.com/posts`

## Results
- GET: 200 OK
- POST: 201 Created
- PUT: 200 OK
- PATCH: 200 OK
- DELETE: 200 OK

## GET
Query parameters: `limit=5`, `userId=1`.
Custom header: `X-Assessment: n8n-REST-API`.

## POST
```json
{
  "title": "N8N API Assessment",
  "body": "Testing POST request using n8n",
  "userId": 1
}
```

## PUT
```json
{
  "id": 1,
  "title": "Updated N8N Assessment",
  "body": "Testing PUT request using n8n",
  "userId": 1
}
```

## PATCH
```json
{
  "title": "PATCH Updated Title"
}
```

## Validation Checklist
- [x] GET executed
- [x] POST executed
- [x] PUT executed
- [x] PATCH executed
- [x] DELETE executed
- [x] Query parameters used
- [x] Custom header added
- [x] JSON bodies sent
- [x] Status codes verified
- [x] n8n workflow executed

See the repository README and exported workflow for implementation details.