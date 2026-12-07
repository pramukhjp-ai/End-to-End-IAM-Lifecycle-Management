# End-to-End IAM Lifecycle Management Using Microsoft Entra ID

## Project Overview

This project demonstrates an end-to-end Identity and Access Management (IAM) lifecycle using Microsoft Entra ID.

The objective is to understand how employee identities are created, how access is assigned, how permissions and group memberships are modified when employees change departments, and how accounts are disabled when employees leave an organization.

A fictional employee named Rahul Sharma was used to demonstrate the Joiner, Mover, and Leaver (JML) lifecycle.

## Technologies Used

- Microsoft Entra ID
- Microsoft Authenticator
- Security Defaults
- Microsoft Entra Security Groups
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC) concepts

---

# Project Implementation

## 1. Microsoft Entra ID Tenant Setup

Created a Microsoft Entra ID tenant named Pramukh Lab to establish a dedicated environment for implementing and testing IAM lifecycle activities.

The tenant was used to manage test users, security groups, authentication settings, and identity-related operations.

![Tenant Setup](screenshots/01-tenant-overview.png)

## 2. User Provisioning

Created a test employee account named Rahul Sharma in Microsoft Entra ID.

Configured the employee's profile information, including:

- Name and User Principal Name (UPN)
- Job title
- Department
- Employee ID

This demonstrates the initial user provisioning process.

![User Provisioning](screenshots/02-rahul-user-created.png)

## 3. Security Group Management

Created department-based security groups to organize users according to their departments.

Groups created:

- GRP-IT-Department
- GRP-HR-Department
- GRP-Finance-Department
- GRP-Security-Department

These groups demonstrate group-based access management.

![Department Security Groups](screenshots/03-department-groups.png)

Added Rahul Sharma to the IT department group based on his initial department assignment.

![User Added to IT Group](screenshots/04-rahul-added-to-it-group.png)

## 4. Authentication and MFA Setup

Enabled Microsoft Entra Security Defaults to establish baseline identity security protections.

Reviewed authentication method settings and registered security information for the test user using Microsoft Authenticator.

This exercise demonstrates the importance of authentication security in IAM.

### Security Defaults

![Security Defaults](screenshots/05-security-defaults-enabled.png)

### Authentication Method Settings

![Authenticator Settings](screenshots/06-authenticator-policy.png)

### Security Information Registration

![Security Information Registration](screenshots/07-mfa-registration.png)

---

# Joiner–Mover–Leaver (JML) Lifecycle

## 5. Joiner – Employee Onboarding

The Joiner process represents onboarding a new employee into an organization.

Rahul Sharma was onboarded as an IT Support Analyst.

Activities performed:

- Created the employee account.
- Configured the employee profile.
- Assigned the IT department.
- Added the employee to the IT security group.

This demonstrates user provisioning and initial group assignment.

![Employee Onboarding Profile](screenshots/08-rahul-onboarding-profile.png)

![Joiner Group Membership](screenshots/09-joiner-group-membership.png)

## 6. Mover – Department Transfer

The Mover process represents an employee changing departments or job responsibilities.

Rahul Sharma was transferred from the IT department to the Security department.

Activities performed:

- Updated the department from IT to Security.
- Changed the job title from IT Support Analyst to Security Analyst.
- Removed the user from the IT security group.
- Added the user to the Security security group.

This demonstrates access modification based on changes in employee responsibilities.

### Updated Employee Profile

![Updated Employee Profile](screenshots/10-mover-updated-profile.png)

### Removed from Previous Department

![Removed from IT Group](screenshots/11-removed-from-it-group.png)

### Added to New Department

![Added to Security Group](screenshots/12-added-to-security-group.png)

## 7. Leaver – Employee Offboarding

The Leaver process represents the offboarding of an employee who leaves an organization.

For this activity, Rahul Sharma's account was disabled and the user's sign-in sessions were revoked.

Activities performed:

- Disabled the employee account.
- Revoked sign-in sessions.
- Verified the account's disabled status.

This demonstrates account deactivation and session revocation during employee offboarding.

### Account Disablement

![Account Disabled](screenshots/13-rahul-account-disabled.png)

### Session Revocation

![Sessions Revoked](screenshots/14-rahul-sessions-revoked.png)

### Offboarding Verification

![Offboarding Verification](screenshots/15-rahul-offboarding-verification.png)

## 8. Audit Log Verification

Reviewed Microsoft Entra audit logs to verify identity lifecycle activities.

The audit logs provide visibility into user management operations, profile changes, group membership modifications, and account disablement.

This demonstrates the importance of audit logging for identity monitoring and accountability.

![IAM Lifecycle Audit Logs](screenshots/16-entra-jml-lifecycle-audit-logs.png)

---

## Key IAM Concepts Demonstrated

- Identity Lifecycle Management
- Joiner–Mover–Leaver (JML)
- User Provisioning and De-provisioning
- Security Group Management
- RBAC Concepts
- Authentication and MFA Registration
- Account Disablement
- Session Revocation
- Audit Log Monitoring

## Project Outcome

Successfully implemented a practical IAM lifecycle demonstration using Microsoft Entra ID.

Gained hands-on experience in creating and managing user identities, assigning group memberships, modifying access during department transfers, disabling accounts during offboarding, and reviewing audit logs.

## Lab Environment and Limitations

This project was implemented using Microsoft Entra ID Free in a personal test tenant.

Conditional Access policies and other premium features requiring additional licensing were not configured.

## Disclaimer

This is a personal learning project conducted in a test environment. Rahul Sharma is a fictional test identity. No production users or organizational systems were modified.
