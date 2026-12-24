# Active Directory Joiner–Mover–Leaver (JML) Lifecycle Lab

## Overview
Executed end-to-end employee onboarding (Joiner) and offboarding (Leaver) Identity & Access Management (IAM) tickets on a Windows Server Domain Controller (`https://serveracademy.com`) using Active Directory Users and Computers (ADUC). Completed all 10 lifecycle tasks independently from ticket requirements without guided instructions.

* **Domain Controller:** `SADC01` (`https://serveracademy.com`)
* **Primary Tool:** Active Directory Users and Computers (ADUC)

---

## 1. Employee Onboarding (Joiner Workflow)
* **Account Provisioning:** Created a new domain user account for incoming hire **Carlos** within the appropriate departmental Organizational Unit.
* **Credential Security:** Enforced **User must change password at next logon** to ensure temporary onboarding credentials are rotated at initial sign-in.
* **Directory Metadata:** Populated Carlos's job title under user profile attributes to maintain accurate role visibility across the directory.
* **Role-Based Access Control (RBAC):** Provisioned departmental and remote network access by adding Carlos to the **Sales Team** and **VPN Users** security groups.

---

## 2. Employee Offboarding (Leaver Workflow)
* **Access Revocation:** Disabled **Kevin's** domain account immediately upon offboarding to block authentication.
* **Privilege & Remote Access Removal:** Removed Kevin from the **VPN Users** security group (and moved his object to the `Disabled Users` OU) to prevent lingering remote access and privilege creep.
* **Audit & Compliance Documentation:** Recorded the offboarding justification in the AD object **Description** field to maintain a verifiable audit trail.
