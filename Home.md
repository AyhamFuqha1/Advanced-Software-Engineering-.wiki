HealthPal – Backend Project Documentation


Quick Links
- [Getting Started](Getting-Started)
- [API Documentation](API-Documentation)
- [API Integration Guide](API-Integration-Guide)
- [Database Guide](Database-Guide)



Project Overview :
HealthPal is a modular digital healthcare platform designed to improve coordination between patients, doctors, donors, NGOs, volunteers, and therapy support groups.
The backend is built following clean modular architecture and integrates external APIs for medical data and translation.

Tech Stack :

Backend:
- NestJS (Node.js + TypeScript)
- TypeORM
- MySQL Database
- JWT Authentication + Guards + Middleware
- Class-validator + DTO layer

External APIs:
- Disease.sh API → Real-time global & country-specific alerts

Tools:
- GitHub
- VSCode
- Postman
- Draw.io

Core Features :

Patients Module:
- Create / update / delete patients
- Make reservations
- Request medicine
- Anonymous therapy chat

Doctors Module:
- CRUD doctors
- Link volunteer doctors
- Manage medical missions

Donors & Donation Requests:
- Donor management
- Create/view donation requests
- Dashboard filtering
- Donations table

Medical NGOs:
- CRUD NGOs
- Workshops
- Health alerts sync

Reservations:
- CRUD reservations
- Auto-translation for medical text
- Linking translations

Health Alerts:
- Real-time API sync with disease.sh
- Store alerts in database per NGO

Translations:
- Manual translation
- Auto-translation (Google Translate API)
- Multi-language support using language map

Support Groups:
- Create mental health support groups
- CRUD operations

Workshops:
- Create workshops
- Link them to NGOs

