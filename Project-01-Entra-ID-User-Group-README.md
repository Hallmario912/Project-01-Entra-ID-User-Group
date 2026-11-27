# Project 01 | Microsoft Entra ID — User & Security Group Management

**Environment:** Microsoft Azure Portal | Microsoft Entra ID  
**AZ-104 domain:** Manage Azure identities and governance  
**Scope:** User provisioning and assigned security group membership.  
**Lab status:** Completed (completion date not recorded in the original notes).

## Objective

Practice identity administration by provisioning a test user, creating a security group, and assigning the user to the group in Microsoft Entra ID.

## Scenario

As an Azure Administrator for a fictional organization, Contoso Corporation, onboard a new employee and establish a security group for organizational access management.

## Architecture

```mermaid
flowchart TD
    A[Azure administrator / Azure Portal] --> B[Microsoft Entra ID]
    subgraph T[Entra ID directory]
        U[Test user: James Carter]
        G[Security group: AZ104-Lab]
        U -->|Assigned membership| G
    end
    B --> U
    B --> G
```

Conceptual identity administration and membership relationship. The group organizes identities; no resource permissions or Azure RBAC role assignments were documented in this lab.

| Resource | Configuration |
|---|---|
| Identity service | Microsoft Entra ID |
| Management interface | Microsoft Azure Portal |
| Test user | James Carter |
| Group name | `AZ104-Lab` |
| Group type | Security |
| Membership type | Assigned |
| Membership | James Carter assigned to the lab group |

## Deployment and configuration

1. Opened Microsoft Entra ID in the Azure Portal.
2. Created a security group named `AZ104-Lab` with the membership type set to **Assigned**.
3. Created a test user account named James Carter.
4. Configured the user's account properties and profile information.
5. Associated the test user with the security group through the user assignment workflow.

This lab was performed through the Azure Portal. No PowerShell, Azure CLI, or Microsoft Graph commands were recorded in the original notes.

## Validation results

| Task | Reported result |
|---|---|
| Security group creation | `AZ104-Lab` created successfully |
| Membership configuration | Assigned membership configured |
| User provisioning | James Carter test account created successfully |
| User profile configuration | Account properties and profile configured |
| Group membership assignment | Test user associated with the security group |

The original lab notes report successful completion. A separate membership verification screenshot, sign-in test, or resource access test was not documented. No troubleshooting incidents were recorded.

## Technical takeaways

- **Microsoft Entra ID:** Centralized identity management for users and groups.
- **User provisioning:** Creating and configuring a directory account as part of an onboarding workflow.
- **Security groups:** Organizing identities to simplify group-based access management rather than managing access individually for every user.
- **Assigned membership:** Administrators explicitly manage which users belong to a group.
- **Access management:** Group membership provides a basis for assigning permissions, but group creation and membership alone do not grant access to an Azure resource.

## Evidence to retain

- The `AZ104-Lab` group overview showing its security group type and Assigned membership configuration.
- The James Carter test user overview with sensitive identifiers redacted as appropriate.
- The group Members page showing the test user assignment.

Suggested evidence for the portfolio; screenshot availability was not confirmed in the supplied notes. Never publish passwords, temporary credentials, or sensitive directory information.

## Cost management and cleanup

No paid resources, license assignments, or billing details were recorded in the original notes. Cleanup was not confirmed. If the test identities are no longer needed, review group membership and remove only the dedicated lab user and security group after confirming they are not used by other exercises or resources.

## Skills demonstrated

Microsoft Entra ID navigation, user account provisioning, security group creation, assigned group membership, and identity administration through the Azure Portal.

**Outcome:** Successfully created a Microsoft Entra ID security group, provisioned a test user, and associated the user with the group as part of a simulated employee onboarding scenario.

**Project series:** AZ-104 Administrator Lab Series.
