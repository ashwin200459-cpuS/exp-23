# Task 23 - JWT Protected Routes

## Overview
Implements JWT-based route protection using Express.js.

### Features
- Hardcoded login route: `/api/login`
- Generates JWT token valid for 1 hour.
- Protected route: `/api/protected` requires Bearer token.
- Middleware verifies and extracts token.

### How to Run
1. `npm install`
2. `npm start`
3. Test via Postman:
   - `POST /api/login` with `{"username":"admin","password":"123456"}`
   - Copy token.
   - `GET /api/protected` with `Authorization: Bearer <token>` header.
