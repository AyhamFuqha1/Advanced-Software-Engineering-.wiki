# Database Guide

## Overview
HealthPal uses **MySQL 8.0+** with **TypeORM** as the Object-Relational Mapper. The database manages healthcare entities including patients, doctors, donors, NGOs, medical missions, workshops, reservations, therapy chats, health alerts, and inventory.

## Database Configuration

### Connection Settings
```bash
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=momoali2003
DB_NAME=healthpal
```

# Database Schema (ERD)

## Core Entities
Patients - Healthcare recipients

Doctors - Medical professionals

Donors - Financial contributors

Medical NGOs - Healthcare organizations

Anonymous Therapy Chats - Mental health support

##Operational Entities
Reservations - Appointment scheduling

Donation Requests - Fundraising needs

Health Alerts - Disease outbreak data

Inventory - Medical supply management

Workshops - Educational sessions

Medical Missions - Outreach programs

Translation - Multilingual support

(Full ERD available at: docs/reprt_finsh.drawio.png)


# Database Setup Commands
## Initial Setup
### 1. Install MySQL (if not installed)
[Ubuntu/Debian:]
sudo apt update
sudo apt install mysql-server
sudo mysql_secure_installation

### 2. Login to MySQL
sudo mysql -u root -p

### 3. Create database (from your README configuration)
CREATE DATABASE healthpal;
USE healthpal;

### 4. Exit MySQL
EXIT;
Development Setup with TypeORM
bash
## Install dependencies
yarn install

## Configure environment
cp .env.example .env
# Edit .env with your MySQL credentials

## Start development server
yarn start:dev
Migrations
Generating Migrations
bash
## After modifying entities, generate migration
yarn typeorm migration:generate -n AddNewFieldToPatients

## Creates file: src/migrations/1234567890123-AddNewFieldToPatients.ts
Running Migrations
bash
## Run all pending migrations
yarn typeorm migration:run

## Revert last migration
yarn typeorm migration:revert

## Show migration status
yarn typeorm migration:show