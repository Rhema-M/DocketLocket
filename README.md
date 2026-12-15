# DocketLocket — Case Management System

## Project Overview

DocketLocket is a digital case management system being developed for VUT Protection Services. The project aims to improve how cases are registered, managed and tracked by replacing manual, paper-based processes with a centralised digital system.

The application is designed to support authorised personnel with case registration, investigator assignments, evidence management, investigation tracking and reporting.

This repository serves as a portfolio record of my contributions to the collaborative project. The complete application and collaborative source code are maintained in the main project repository.

**Main Project Repository:** [DocketLocket](https://github.com/enkhosini/DocketLocket)

## Technologies

| Area | Technologies |
|---|---|
| Frontend | Vue 3, JavaScript |
| Backend | Python, Flask |
| Database | PostgreSQL |
| Authentication | JSON Web Tokens (JWT) |
| Access Control | Role-Based Access Control (RBAC) |
| Development Tools | Git, GitHub, VS Code |

## Project Features

The wider DocketLocket application is designed around the following functionality:

- **Authentication:** User login and authentication.
- **Role-Based Access Control:** Restricting application functionality according to user roles and permissions.
- **Dashboard:** Providing users with access to relevant case-management information.
- **Case Management:** Registering and managing investigation cases.
- **Investigator Assignment:** Associating investigators with cases.
- **Evidence Management:** Recording and managing evidence associated with investigations.
- **Audit Logging:** Supporting accountability through activity records.
- **Reporting:** Supporting the generation of investigation-related reports.

## My Contributions

My work on DocketLocket has primarily involved authentication, authorisation and backend case registration.

### 1. Authentication and Role-Based Access Control

I contributed to the development of the application's authentication and authorisation structure, focusing on how user roles and permissions determine access to system functionality.

My contributions included:

- Implementing JWT-based authentication functionality.
- Developing a role and permission structure.
- Defining system roles and their associated permissions.
- Supporting assignable permissions and configurable access.
- Implementing access scopes, including `Assigned` and `Limited` scopes.
- Handling invalid and unrecognised roles.
- Supporting permission-aware dashboard access.
- Developing and running tests for the RBAC implementation.

The RBAC work included roles such as system administrators, directors, investigation managers, investigators, evidence custodians, internal auditors and legal services personnel.

### 2. Backend Case Registration and JSON Processing

I also contributed to the backend case-registration workflow, focusing on how case information submitted through the Vue 3 frontend is received, validated and mapped into database-ready records.

This involved working with the JSON data submitted by the `NewCase.vue` form and preparing the backend processing logic.

My contributions included:

- Working on the frontend-to-backend JSON data structure.
- Receiving and validating case-registration JSON through the Flask backend.
- Mapping frontend fields to the corresponding relational data model.
- Identifying fields that could not be represented by the existing logical database model.
- Documenting proposed database-model updates for information that needed additional storage support.
- Mapping participant information, including victims, suspects, complainants and witnesses.
- Associating participants with cases through their respective involvement types.
- Developing the case mapper, service and repository components.
- Implementing transaction handling, including rollback when database insertion operations fail.
- Writing and running unit and integration tests for the case-registration workflow.

The workflow was designed to process the submitted data in stages:

1. Receive JSON data from the frontend.
2. Validate the submitted information.
3. Map the JSON into database-ready records.
4. Identify any unsupported or unmapped information.
5. Insert the case record.
6. Insert associated participants.
7. Link participants to the case using their involvement types.
8. Roll back the transaction if an insertion fails.

This work helped establish a structured approach to processing case information while identifying areas where the existing database model could be improved.

## Collaboration and Project Ownership

DocketLocket is a collaborative project, and the complete application is maintained in the main repository:

[View the complete DocketLocket project](https://github.com/enkhosini/DocketLocket)

This repository is intended to document my individual contributions and provide a reference to the wider project. It does not represent ownership of the entire application or all of its components.

Some aspects of the work, particularly database setup and integration, are handled collaboratively with the other project contributors.

## Learning Outcomes

Working on DocketLocket has provided practical experience in:

- Designing role-based permission systems.
- Implementing authentication and authorisation logic.
- Developing Flask backend functionality.
- Processing and validating JSON data.
- Mapping application data to relational database structures.
- Designing service and repository layers.
- Managing database transactions and rollback behaviour.
- Writing unit and integration tests.
- Collaborating on a multi-component software project.
- Identifying data-model limitations and documenting proposed improvements.

## Project Repository

**Project owner:**[SM Mdlovu](https://github.com/enkhosini)
**Main collaborative repository:** [https://github.com/enkhosini/DocketLocket](https://github.com/enkhosini/DocketLocket)
