# HNG14-Stage2-Postman
Structured API test scenarios, security analysis, and bug reports for the Zedu backend  covering authentication, authorization, BOLA/IDOR, XSS, and boundary testing. HNG Internship Stage 2.

Zedu API QA & Bug Report — HNG Stage 2
A structured quality assurance exercise on the Zedu backend API, completed as part of the HNG Internship Stage 2 task. This repository documents 25 test scenarios executed in Postman, covering functional, security, authorization, and boundary testing — along with formal bug reports for every defect discovered.

📋 What's Inside
Full test scenarios table + bug report
Postman Collection
All 25 requests with pre/post scripts and environments

🧪 Test Coverage

Authentication — Registration, login, missing fields, invalid credentials
Authorization — Bearer token validation, invalid/expired tokens
BOLA / IDOR — Broken Object Level Authorization checks across user endpoints
Security — SQL injection, XSS payload injection, enumeration risks
Boundary Testing — Extreme input lengths, malformed data, invalid types
Users & Profile — Get user, update profile, avatar upload
Activity — Organisation mentions with and without membership


🐛 Bugs Found
BUG-API-001 — Missing Token on Login (Critical)
POST /auth/login returns 200 OK with a success message but the response body does not include the expected token field. Without this token, no authenticated endpoint can be accessed after login.
BUG-API-002 — XSS Payload Accepted During Registration (Critical)
POST /auth/register successfully creates a user when a script tag is submitted in the name field (<script>alert(1)</script>). The input is not sanitised or rejected, creating a stored XSS vulnerability.
BUG-API-003 — Login Error Reveals Too Much (Medium)
When an incorrect password is entered, the error response reveals that specifically the password is wrong — rather than a generic "invalid credentials" message. This is an enumeration risk that makes credential stuffing easier for attackers.

🔐 Key Security Finding — BOLA / IDOR
OWASP ranks Broken Object Level Authorization (BOLA) as the #1 API security risk globally. During testing, the endpoint PATCH /users/{userId}/status was tested with a different user's ID. A properly secured backend must verify the relationship between the requesting user and the resource being accessed before processing — not just check that the user is authenticated.
Notably, automated scanners cannot detect IDOR. It requires manual, logic-aware testing.

🛠 Tools Used

Postman — Request execution, environment variables, pre-request and test scripts
Google Sheets — Test scenario documentation and bug reporting


📎 Links

[View Test Scenarios & Bug Report](https://docs.google.com/spreadsheets/d/1dJ-ixxkJljMyNtF7r5ZqlEFV5AoDq0sm5DWciCWFrOI/edit?usp=sharing)


[View Postman Collection](https://obiekwekosi32-5111025.postman.co/workspace/Maureen-Obiekwe's-Workspace~82a3b1c5-5762-4a06-87d3-e220c7039fb6/collection/undefined?action=share&creator=54188540&active-environment=54188540-736c9450-d1db-4d5b-94d6-000c7b943603)

👤 Author
[Maureen Obiekwe]
HNG Internship — Stage 2
## 🔗 Connect With Me

[![X (Twitter)](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/humanai_ma)


[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maureen-obiekwe)
