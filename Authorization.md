# Authorization
Authorization Overview

Authorization in HealthPal is Role-Based Access Control (RBAC), ensuring each user can only perform actions that match their permissions.

This prevents unauthorized data access and maintains system security.

## Role-Based Access Flow
1) User logs in

They receive a JWT that contains their role.

2) User calls a protected endpoint

The system checks:

Is the JWT valid?

What is the user's role?

Does this endpoint require a specific role?

3) Access Granted or Denied

If the role matches → request continues.
If not → system returns:

## 403 Forbidden

Roles Implemented

HealthPal defines clear roles:

admin — full access to all modules

doctor — can manage health alerts and related data

patient — limited to personal medical data

Components Used
Roles Decorator

Used to tag endpoints with allowed roles:

## @Roles('admin')

RolesGuard

Checks if the user has permission to access the route:

Reads user role from JWT

Compares it with the required role

Grants or denies access accordingly

JWT Auth Guard

Ensures the user is authenticated before checking their permissions:
----------
@UseGuards(JwtAuthGuard, RolesGuard)

Example from the Project
Admin-only route:
@Roles('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
@Get('/all-alerts')
getAllAlerts() {
  return this.healthAlertsService.findAll();
}
--------
Doctor-only route:
@Roles('doctor')
@UseGuards(JwtAuthGuard, RolesGuard)
@Post('/create')
createAlert() {
  return this.healthAlertsService.create();
}




Why Use Authorization?
 Protects sensitive medical data

Only authorized people (doctor/admin) can manage health alerts.

 Prevents abuse

Restricts destructive actions like deleting alerts or modifying medical data.

 Enforces system rules

Ensures each user operates within their allowed scope.

##  Summary

Authorization ensures:

Every route is protected

Users act only within allowed permissions

System remains secure, consistent, and compliant