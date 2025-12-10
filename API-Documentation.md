### **3. API-Documentation.md**
```markdown
# API Documentation

## Base URL
- Development: `http://localhost:3000/api/v1`
Endpoints
Patients
POST /patients
GET /patients
GET /patients/:id
PATCH /patients/:id
DELETE /patients/:id  

Patient Reservations
POST /patients/:id/reservation

Request Medicine
POST /patients/:id/requestMedicine
POST /patients/requestMedicine

Doctors
POST /doctor
GET /doctor
GET /doctor/:id
PATCH /doctor/:id
DELETE /doctor/:id

Donors
POST /donors
GET /donors
GET /donors/:id
PATCH /donors/:id
DELETE /donors/:id

Donation Requests
POST /don-req
GET /don-req
GET /don-req/:id
PATCH /don-req/:id
DELETE /don-req/:id
GET /don-req/dashboard/:id

Medical NGOs
POST /medical-ngos
GET /medical-ngos
GET /medical-ngos/:id
PATCH /medical-ngos/:id
DELETE /medical-ngos/:id

Reservations
POST /reservations
GET /reservations
GET /reservations/:id
PATCH /reservations/:id
DELETE /reservations/:id

Anonymous Therapy Chats
POST /anonymous-therapy-chats
GET /anonymous-therapy-chats
GET /anonymous-therapy-chats/:id
DELETE /anonymous-therapy-chats/:id

Health Alerts
GET /health-alerts/external
POST /health-alerts/sync/:medical_id/:country

Translation
POST /translation/medical