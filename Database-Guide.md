# Database Guide

## Overview
The HealthPal backend uses a relational MySQL database designed to support modular healthcare operations.
The schema is structured to ensure data integrity, scalability, and clear relationships between system modules.

## Database Configuration
The system uses MySQL with TypeORM as the ORM layer.

Main configuration parameters:
- Database: healthpal
- Host: localhost
- Port: 3306
- ORM: TypeORM

## Connection Settings
Database connection is configured inside the main application module using TypeORM.
Environment variables are used to store sensitive credentials such as username and password.

## Database Schema (ERD)
The ERD represents all core entities and their relationships, including:
- Patients
- Doctors
- Donors
- Medical NGOs
- Reservations
- Donations
- Health Alerts
- Workshops
- Support Groups
- Anonymous Therapy Chats
- Translations
- Medical Missions
- Inventory
- and more----

The ERD file is available in the documentation folder.

## Core Entities
Each module has its own entity mapped using TypeORM decorators.
Primary keys and foreign keys are enforced to maintain referential integrity.

Examples of entity relationships:
- A patient can have multiple reservations
- A reservation can have multiple translations
- NGOs are linked to workshops and health alerts
- Doctors can participate in medical missions

## Database Setup Commands

### Initial Setup
Install MySQL if not already installed.

Create the database:
CREATE DATABASE healthpal;


## Install Dependencies
Install all backend dependencies:
yarn install

## Configure Environment
Set your database credentials inside the environment configuration file.

## Start Development Server
Run the backend server:
yarn start:dev

## Migrations
After modifying entities, generate migrations:
yarn typeorm migration:generate src/migrations/InitMigration

Run all pending migrations:
yarn typeorm migration:run

Revert last migration:
yarn typeorm migration:revert

Show migration status:

<img width="2593" height="2185" alt="reprt_finsh drawio" src="https://github.com/user-attachments/assets/95a18b58-425e-4eda-b17e-d240b33d0327" />

