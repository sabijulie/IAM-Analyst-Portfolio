# Role-Based Access Control (RBAC) with Keycloak

## 1. Lab Objective

The objective of this lab was to configure and test Role-Based Access Control (RBAC) using Keycloak.

The lab focused on managing user access through realm roles, client roles, and group-based assignments.

It also explored direct role assignments, multiple group memberships, department transfers, access reviews, and user deprovisioning.

### Environment and Tools

- Operating System: Windows 11 Pro
- Container Platform: Docker Desktop
- Identity and Access Management: Keycloak
- Database: PostgreSQL
- Protocol: OpenID Connect (OIDC)

### Key Concepts

- Role-Based Access Control (RBAC)
- Realm roles and client roles
- Group-based role assignment
- Direct user-role assignment
- Role inheritance
- Least privilege
- Access reviews
- Deprovisioning

## 2. IAM Architecture

### Realm

A dedicated realm named `empresa-lab` was created to isolate the lab environment from the default Keycloak realm.

### Users and Groups

Three test users and three organizational groups were created.

| Username | Group | Department |
|---|---|---|
| ana | IT Support | IT Support |
| martin | Security | Security |
| lucas | IT Administration | IT Administration |

### Realm Roles

Three realm roles were created to represent organization-wide responsibilities.

| Realm Role | Purpose |
|---|---|
| `support_agent` | Represents an IT Support responsibility |
| `security_analyst` | Represents a Security responsibility |
| `it_administrator` | Represents an IT Administration responsibility |

### OIDC Clients and Client Roles

Three OpenID Connect clients were configured.

| Client | Client Role | Purpose |
|---|---|---|
| `helpdesk` | `ticket_agent` | Access to helpdesk-related resources |
| `security-center` | `security_report_viewer` | Access to security reports |
| `it-management` | `system_config_manager` | Access to IT management resources |

### Group-Based Role Assignment

Each organizational group was configured with one realm role and one client role.

Users received these role mappings through their group memberships rather than through individual assignments.

## 3. Group-Based Access Management

Users were assigned to their corresponding organizational groups.

The group memberships provided the following role mappings:

| Group | Realm Role | Client Role |
|---|---|---|
| IT Support | `support_agent` | `ticket_agent` |
| Security | `security_analyst` | `security_report_viewer` |
| IT Administration | `it_administrator` | `system_config_manager` |

### Role Inheritance Verification

The inherited roles were verified through the user Role Mapping interface by enabling the "Show inherited roles" option.

This demonstrated that users can receive roles through group membership without requiring individual role assignments.

### Department Transfer Scenario

A department transfer was simulated by moving Ana from IT Support to Security.

The following changes were observed:

- Ana was removed from the IT Support group.
- Ana was added to the Security group.
- The roles inherited from IT Support were no longer assigned to her through that group.
- The roles associated with Security became available through her new group membership.

This demonstrated how group-based access management simplifies changes in employee responsibilities.

## 4. Multiple Group Assignments

Ana was temporarily assigned to both Security and IT Support.

She inherited the roles associated with both groups.

After removing her from IT Support while retaining her Security membership:

- IT Support-derived roles were no longer inherited.
- Security-derived roles remained inherited.

This demonstrated how Keycloak handles multiple group memberships and their associated role mappings.

## 5. Access Review Concepts

The lab demonstrated why IAM Analysts must identify all sources of a user's access.

Role assignments can originate from:

- Direct user assignments.
- Group memberships.
- Multiple group memberships.

During an access review, an analyst should verify whether each assignment is still required for the user's current responsibilities.

Unnecessary direct assignments or outdated group memberships can result in excessive or inappropriate access.

The principle of least privilege should guide these reviews.

## 6. User Deprovisioning

A user departure scenario was simulated using Ana's account.

The following actions were performed:

1. Reviewed the user's group memberships.
2. Removed the user from the assigned groups.
3. Removed the remaining direct role assignments.
4. Disabled the user account.
5. Retained the user record instead of permanently deleting it.

### Verification

The following conditions were verified:

- The user account still existed.
- The account was disabled.
- The group memberships had been removed.
- Direct role assignments had been removed.
- The user no longer had the previously configured role assignments.

### Important Consideration

Disabling a Keycloak account prevents future authentication, but existing application sessions or previously issued tokens may require separate invalidation.

This distinction is important when designing a complete deprovisioning process.

## 7. Lab Results

The following practical exercises were completed:

| Exercise | Result |
|---|---|
| Create a dedicated realm | Completed |
| Create test users | Completed |
| Create organizational groups | Completed |
| Create realm roles | Completed |
| Configure OIDC clients | Completed |
| Create client roles | Completed |
| Assign roles to groups | Completed |
| Verify inherited roles | Completed |
| Simulate a department transfer | Completed |
| Test direct role assignments | Completed |
| Test multiple group memberships | Completed |
| Remove obsolete group-based access | Completed |
| Perform user deprovisioning | Completed |

## 8. Skills Practiced

Through this lab, the following IAM skills were practiced:

- Managing identities and organizational groups.
- Configuring realm roles and client roles.
- Implementing group-based role assignments.
- Understanding direct and inherited role mappings.
- Managing access during department transfers.
- Identifying multiple sources of access.
- Understanding access review requirements.
- Performing basic user deprovisioning.
- Distinguishing account disabling from permanent deletion.

## 9. Limitations and Future Improvements

This lab used Keycloak to configure identity and role mappings.

The OIDC clients were configured in Keycloak, but no separate applications were developed to consume tokens and enforce application-level authorization.

Potential future improvements include:

- Integrating a test application with Keycloak using OIDC.
- Inspecting access tokens and their role claims.
- Testing application authorization based on roles.
- Exploring automated user provisioning and deprovisioning.
- Exploring role governance and periodic access reviews.

## 10. Conclusion

This lab provided practical experience with Role-Based Access Control using Keycloak.

It demonstrated how group-based role assignments can simplify access management, how direct assignments can create additional access paths, and why IAM Analysts must review all sources of access during department transfers and employee departures.

The exercises also reinforced the importance of least privilege and proper deprovisioning procedures.
