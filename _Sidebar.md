# Authentication

## Authentication Overview

The HealthPal Platform implements JWT-based Authentication to securely verify user identity before accessing any protected API endpoints.
This mechanism ensures that only registered and validated users can communicate with the system.

Authentication in our project follows a clean and structured flow consistent with NestJS best practices.

## Authentication Flow
1) User Login

The user sends login credentials (email/username + password) to:

POST /auth/login

## 2) Credentials Validation

The AuthService:

Searches for the user in the database

Uses bcrypt to compare the hashed password

If valid → proceeds

If invalid → throws UnauthorizedException

## ## 3) Generate JWT Token

When authentication succeeds, the system returns:

{
  "access_token": "JWT_TOKEN_HERE"
}


The token contains:

user_id

role

expiration date

This token is required for all future requests.

Components Used
AuthModule

Organizes authentication logic and registers:

AuthService

AuthController

Passport strategies

JWT strategy

## AuthService

## Responsible for:
 Validating user credentials
 Hashing & verifying passwords
 Generating JWT tokens
 Returning authenticated user data

## AuthController

Defines authentication routes:
 /login
  /register (if enabled)
Handles all user authentication requests.

## JWT Strategy

Ensures that:

Every request contains a valid JWT

Token is not expired

User still exists in the system


Simple & secure

No server-side sessions — token is self-contained.

 Works perfectly for APIs

Mobile, web, or third-party clients can authenticate easily.

 Integrates naturally with NestJS

Nest provides @UseGuards(AuthGuard('jwt')), which simplifies securing routes.

 ## Summary

Authentication ensures:

Only verified users can use the system

Login produces a secure token

Tokens protect all sensitive API endpoints