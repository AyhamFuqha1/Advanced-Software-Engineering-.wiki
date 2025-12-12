API Documentation – HealthPal Backend

==============================
Authentication
==============================
POST   /login
Authenticate user and return JWT token.


==============================
Patients Module
==============================
POST   /patients
GET    /patients
GET    /patients/:id
PATCH  /patients/:id
DELETE /patients/:id

POST   /patients/:id/reservation
POST   /patients/:id/requestMedicine
POST   /patients/requestMedicine


==============================
Doctors Module
==============================
POST   /doctor
GET    /doctor
GET    /doctor/:id
PATCH  /doctor/:id
DELETE /doctor/:id

POST   /doctor/:id/group/:id_group


==============================
Donors Module
==============================
POST   /donors
GET    /donors
GET    /donors/:id
PATCH  /donors/:id
DELETE /donors/:id

POST   /donors/:id/inventors
POST   /donors/:id/donation


==============================
Donation Requests Module
==============================
POST   /don-req
GET    /don-req
GET    /don-req/:id
PATCH  /don-req/:id
DELETE /don-req/:id
GET    /don-req/dashboard/:id


==============================
Medical NGOs Module
==============================
POST   /medical-ngos
GET    /medical-ngos
GET    /medical-ngos/:id
PATCH  /medical-ngos/:id
DELETE /medical-ngos/:id

POST   /medical-ngos/:id/healthalert
POST   /medical-ngos/:id/workshops


==============================
Reservations Module
==============================
POST   /reservations
GET    /reservations
GET    /reservations/:id
PATCH  /reservations/:id
DELETE /reservations/:id


==============================
Requesting Medicine Module
==============================
POST   /requesting-medicine
GET    /requesting-medicine
GET    /requesting-medicine/:id
PATCH  /requesting-medicine/:id
DELETE /requesting-medicine/:id


==============================
Health Alerts Module
==============================
GET    /health-alerts/external
GET    /health-alerts/external/:country
POST   /health-alerts/sync/:medical_id/:country

GET    /health-alerts
GET    /health-alerts/:id
PATCH  /health-alerts/:id
DELETE /health-alerts/:id


==============================
Health Guides Module
==============================
POST   /health-guides
GET    /health-guides
GET    /health-guides/:id
PATCH  /health-guides/:id
DELETE /health-guides/:id


==============================
Inventors Module
==============================
POST   /inventors
GET    /inventors
GET    /inventors/:id
PATCH  /inventors/:id
DELETE /inventors/:id


==============================
Translations Module
==============================
POST   /translations
GET    /translations
GET    /translations/:id
PATCH  /translations/:id
DELETE /translations/:id

GET    /translations/:reservation_id/:language
POST   /translations/:reservation_id/:language


==============================
Support Groups Module
==============================
POST   /support-groups
GET    /support-groups
GET    /support-groups/:id
PATCH  /support-groups/:id
DELETE /support-groups/:id


==============================
Volunteer Doctors Module
==============================
POST   /volunteer-doctors
GET    /volunteer-doctors
GET    /volunteer-doctors/:id
PATCH  /volunteer-doctors/:id
DELETE /volunteer-doctors/:id


==============================
Workshops Module
==============================
POST   /workshops
GET    /workshops
GET    /workshops/:id
PATCH  /workshops/:id
DELETE /workshops/:id
