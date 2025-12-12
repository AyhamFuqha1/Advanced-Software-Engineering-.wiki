# API Integration Guide

## Overview
This section describes how HealthPal integrates with external APIs to enhance the healthcare platform.
The integrations focus on providing real-time health data and automated medical text translation.

## External APIs Used

### disease.sh API
The disease.sh API is used to fetch real-time global and country-specific health statistics.
This data supports health alerts and medical awareness features for NGOs and medical entities.

**Used Data:**
- Total cases
- Deaths
- Recoveries
- Active cases
- Tests
- Country information

**Integration Purpose:**
- Provide up-to-date health alerts
- Support decision-making for medical NGOs
- Store synchronized data in the database

**Example Endpoint:**
POST /health-alerts/sync/:medical_id/:country

---


## Implementation Details
- External API calls are handled inside the Service Layer
- API responses are validated before saving to the database
- Errors are handled using NestJS exception filters
- Role-based access control is applied to sensitive endpoints

## Security Considerations
- External APIs are accessed server-side only
- JWT authentication protects all integration endpoints
- Only Admin roles can trigger synchronization actions

## Summary
The API Integration layer ensures HealthPal remains data-driven, multilingual, and reliable by safely integrating trusted external services.
