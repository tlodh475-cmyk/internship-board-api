Internship Board REST API (v1)

A RESTful API built with Node.js, Express, and SQLite (node:sqlite) for managing internship listings with search, filtering, pagination, strict input validation, and parameterized SQL queries.

Setup & Run Locally

bash
npm install
npm run seed
npm start
Use code with caution.
The server runs on http://localhost:3000 by default (configurable via .env).

Run Automated Tests

bash
npm test
Use code with caution.

Endpoints Summary


Method	Endpoint	Description	Status Codes
GET
	/api/health	Health check	200
GET
	/api/internships	List internships (q, domain, mode, page, pageSize)	200, 400
GET
	/api/internships/:id	Get a single internship by ID	200, 404
POST
	/api/internships	Create a new internship (returns Location header)	201, 400, 409
PATCH
	/api/internships/:id	Partially update an existing internship	200, 400, 404
DELETE
	/api/internships/:id	Delete an internship	204, 404

Endpoints SummaryExport to Sheets

Example Requests & Responses


1. List Internships with Filter & Pagination

Request: GET /api/internships?domain=Full%20Stack%20Development&page=1&pageSize=2
Response (200 OK):
json
{
  "status": "ok",
  "data": [
    {
      "id": "INT-101",
      "title": "Frontend Intern",
      "domain": "Full Stack Development",
      "mode": "Remote",
      "location": "India",
      "skills": ["HTML", "CSS", "JavaScript"],
      "openings": 3,
      "duration_weeks": 6,
      "apply_by": "2027-02-11",
      "applications_open": true,
      "summary": "Build and test features for the learning platform that volunteers and students use every week.",
      "team": "Learning Platform",
      "organisation": "Tarang Learning Collective"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 2,
    "total": 4,
    "totalPages": 2
  }
}
Use code with caution.

2. Validation Error Example

Request: POST /api/internships with { "id": "BAD", "title": "Hi" }
Response (400 Bad Request):
json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Some fields are not valid",
    "details": [
      { "field": "domain", "message": "Required" },
      { "field": "id", "message": "Must match INT- followed by 3 or more digits" },
      { "field": "title", "message": "3-80 characters" }
    ]
  }
}
Use code with caution.
