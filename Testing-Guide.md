# Testing Guide

## Testing Strategy
HealthPal follows a comprehensive testing strategy to ensure healthcare data reliability and system stability. Given the sensitive nature of medical data, testing is critical.

## Testing Tools
- **Unit Testing**: Jest
- **E2E Testing**: Supertest + Jest
- **Test Coverage**: Jest --coverage
- **Mocking**: Jest mocks

## Test Structure

tests/
├── unit/ # Unit tests
│ ├── auth/
│ ├── patients/
│ ├── doctors/
│ └── services/
├── integration/ # Integration tests
│ ├── api/
│ ├── database/
│ └── external-apis/
├── e2e/ # End-to-end tests
│ ├── patient-flow/
│ └── donation-flow/
└── fixtures/ # Test data
├── patients.json
└── doctors.json

## Running Tests

### All Tests
```bash
# Run all tests
yarn test

# Watch mode (auto-rerun on changes)
yarn test:watch

# Test coverage report
yarn test:coverage

# Specific test file
yarn test tests/unit/patients/patients.service.spec.ts