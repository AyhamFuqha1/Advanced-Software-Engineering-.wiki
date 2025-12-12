# Getting Started – HealthPal Backend

## Overview
This guide explains how to set up and run the HealthPal backend project locally for development and testing.

## Prerequisites
- Node.js (v18 or higher)
- MySQL Server
- Git
- Yarn or npm
- Postman (recommended for API testing)



## Install Dependencies
yarn install
# or
npm install


## Environment Configuration
Create a `.env` file in the project root with the following values:

env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=healthpal


## Database Setup
- Create a MySQL database named `healthpal`
- Import the provided SQL dump if available
- Ensure database credentials match the `.env` file

## Run the Application
yarn start:dev
# or
npm run start:dev

The server will start on:
http://localhost:5000

## API Testing
- Use Postman to test endpoints
- Import the Postman collection if provided
- Add the JWT token to Authorization header:
Authorization: Bearer <token>


## Common Issues
- Database connection errors → check MySQL service & credentials
- Unauthorized errors → ensure JWT token is valid
- Port conflicts → ensure port 5000 is free

## Notes
- This project uses role-based access control
- Some endpoints require Admin role
- External APIs require active internet connection
