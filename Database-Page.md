## Overview
This database supports an API scanning and management platform, handling user accounts, API registration, endpoint tracking, scanning operations, results, vulnerabilities, and reporting. Below is a full breakdown of each table and their relationships.

---

## users

| Column         | Type         | Description                                  |
|----------------|--------------|----------------------------------------------|
| id             | SERIAL PK    | Unique user ID                               |
| username       | TEXT         | Unique display name                          |
| email          | TEXT         | Unique email address                         |
| password_hash  | TEXT         | Hashed password                              |
| created_at     | TIMESTAMP    | Registration time                            |
| role           | TEXT         | Role: 'user', 'admin', etc (default: user)   |

---

## apis

| Column      | Type         | Description                                   |
|-------------|--------------|-----------------------------------------------|
| id          | SERIAL PK    | API ID                                        |
| user_id     | INTEGER FK   | Owner user ID (users.id)                      |
| name        | TEXT         | Human-friendly API name                       |
| base_url    | TEXT         | Root URL for the API                          |
| imported_on | TIMESTAMP    | API registration time                         |

---

## api_access

| Column      | Type         | Description                                   |
|-------------|--------------|-----------------------------------------------|
| user_id     | INTEGER FK   | User ID (users.id)                            |
| api_id      | INTEGER FK   | API ID (apis.id)                              |
| permission  | TEXT         | Permission: read, write, admin (default: read)|

*Composite PK: (user_id, api_id)*

---

## endpoints

| Column         | Type         | Description                               |
|----------------|--------------|-------------------------------------------|
| id             | SERIAL PK    | Endpoint ID                               |
| api_id         | INTEGER FK   | API ID (apis.id)                          |
| method         | TEXT         | HTTP method (GET, POST, etc)              |
| url            | TEXT         | Endpoint URL path                         |
| requires_auth  | BOOLEAN      | Requires authentication?                  |
| tags           | TEXT         | Tags for search/filter                    |
| category       | TEXT         | Endpoint category                         |

---

## scan_profiles

| Column      | Type         | Description                                 |
|-------------|--------------|---------------------------------------------|
| id          | SERIAL PK    | Profile ID                                  |
| user_id     | INTEGER FK   | Owner user ID (users.id)                    |
| name        | TEXT         | Profile name                                |
| description | TEXT         | Profile description                         |
| created_on  | TIMESTAMP    | Creation timestamp                          |

---

## scans

| Column        | Type         | Description                                |
|---------------|--------------|--------------------------------------------|
| id            | SERIAL PK    | Scan ID                                    |
| user_id       | INTEGER FK   | Initiator user (users.id)                  |
| api_id        | INTEGER FK   | Target API (apis.id)                       |
| profile_id    | INTEGER FK   | Profile used (scan_profiles.id)            |
| started_at    | TIMESTAMP    | Start time                                 |
| completed_at  | TIMESTAMP    | End time                                   |
| status        | TEXT         | running, complete, etc (default: running)  |

---

## scan_results

| Column        | Type         | Description                                |
|---------------|--------------|--------------------------------------------|
| id            | SERIAL PK    | Result ID                                  |
| scan_id       | INTEGER FK   | Scan ID (scans.id)                         |
| endpoint_id   | INTEGER FK   | Endpoint (endpoints.id)                    |
| test_name     | TEXT         | Name of vulnerability test                 |
| severity      | TEXT         | Severity of finding                        |
| cvss_score    | REAL         | CVSS numeric score                         |
| description   | TEXT         | Details of finding                         |
| mitigation    | TEXT         | Mitigation advice                          |
| evidence      | TEXT         | Proof/response                             |
| response_code | INTEGER      | HTTP response code                         |

---

## vulnerability_tests

| Column          | Type        | Description                                |
|-----------------|-------------|--------------------------------------------|
| id              | SERIAL PK   | Test ID                                    |
| name            | TEXT        | Test name                                  |
| category        | TEXT        | Category                                   |
| description     | TEXT        | Description                                |
| default_severity| TEXT        | Baseline risk level                        |

---

## reports

| Column       | Type         | Description                                 |
|--------------|--------------|---------------------------------------------|
| id           | SERIAL PK    | Report ID                                   |
| scan_id      | INTEGER FK   | Scan ID (scans.id)                          |
| format       | TEXT         | Format (pdf, json, etc)                     |
| file_path    | TEXT         | File path                                   |
| generated_at | TIMESTAMP    | Generation timestamp                        |

---

## Entity Relationships

- **users** own **apis**, **scan_profiles**, and **scans**
- **apis** have many **endpoints**, can be shared with **users** via **api_access**
- **scans** are performed using a **scan_profile**, target an **api**, and generate **scan_results**
- **scan_results** reference **vulnerability_tests**
- **reports** are created per **scan**

---

## Quick Reference

- **User Permissions:** `api_access`
- **API & Endpoints:** `apis`, `endpoints`
- **Scanning Workflow:** `scan_profiles` → `scans` → `scan_results`
- **Vuln Catalog:** `vulnerability_tests`
- **Reports:** `reports`

---

## Diagram (Text)

