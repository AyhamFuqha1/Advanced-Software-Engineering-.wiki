# Architecture Overview

The HealthPal Platform is built on the Model–View–Controller (MVC) architectural pattern, adapted within the NestJS framework.
This structure organizes the application into clear, maintainable layers and supports clean separation of concerns.

## Project Structure
### Model:

Contains the Entities and DTOs that define the data schema, validation rules, and structure of the information flowing through the application.

Entity: Represents how Health Alerts are stored in the database (alert_id, medical_id, data).

DTOs: Define the expected shape of incoming data and apply validation (CreateHealthAlertDto, UpdateHealthAlertDto).

Responsible for:
 Data schema
 Validation
 Interaction with ORM/database through the Service layer

### Controller:

Handles all incoming HTTP requests and delegates business operations to the Service layer.

HealthAlertsController manages routes for:
 Creating Health Alerts
 Retrieving Alerts
 Updating Alerts
 Deleting Alerts

Responsible for:
 Routing
 Input validation (via ValidationPipe)
 Returning responses (JSON)

### Service (Business Logic):

Implements the core application logic and interacts with the Model layer.

HealthAlertsService contains:
 CRUD operations
 Database access
 Business rules

Responsible for:
 Processing incoming data
 Performing operations on the database
 Returning results to the Controller

Router:

In NestJS, routing is handled automatically through the Controller decorators (@Controller(), @Get(), @Post(), etc.)

Maps each HTTP request to the correct Controller method.

### Middleware:

Optional logic that runs before request handlers.
(We did not add custom middleware in this project, but NestJS supports it if needed.)

### Config:

Stores environment variables and application settings (ex: database configuration inside app.module.ts).
Ensures clean and organized configuration management across the application.

Motivation for Using MVC
Organized Codebase:

MVC ensures a structured and maintainable project. Each part of the system has a clear purpose, making it easy to expand and navigate.

### Scalability:

The modular nature of MVC (Models, Controllers, Services) allows easy scaling of the application. New features can be added without affecting existing functionality.

Separation of Concerns:

Controllers handle HTTP requests

Services handle logic

Models handle data
This separation reduces complexity and improves testability.

### Reusability:

Business logic inside Services can be reused across multiple Controllers or modules.