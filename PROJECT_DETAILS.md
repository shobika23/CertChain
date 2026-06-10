# 1. Project Title

**Blockchain Certificate & Degree Verification System**

A secure blockchain-based platform for issuing, storing, and verifying academic certificates and degrees. The system uses QR codes and blockchain technology to prevent certificate forgery and provide instant verification.

---

# 2. Problem Statement

Educational institutions face challenges in managing and verifying certificates due to certificate forgery, manual verification processes, and data tampering risks. Employers often spend significant time validating academic credentials. A secure and transparent verification mechanism is required to ensure the authenticity of certificates and degrees.

---

# 3. Project Objectives

* Eliminate fake and forged certificates.
* Provide secure certificate storage using blockchain technology.
* Enable instant certificate verification through QR codes.
* Reduce manual verification efforts for institutions and employers.
* Ensure transparency, integrity, and trust in academic credential management.
* Maintain tamper-proof certificate records.

---

# 4. Module List

## Admin Module

* Admin Login
* Student Management
* Certificate Generation
* Certificate Upload
* Blockchain Hash Storage
* Verification Log Management

## Student Module

* Student Login
* View Certificates
* Download Certificates
* Share Certificate

## Verifier Module

* QR Code Scanning
* Certificate Verification
* Verification Status Display
* Verification History

## Blockchain Module

* Hash Generation
* Smart Contract Interaction
* Blockchain Storage
* Certificate Validation

---

# 5. Table List

## Users

| Field Name | Type    |
| ---------- | ------- |
| user_id    | Integer |
| name       | String  |
| email      | String  |
| password   | String  |
| role       | String  |

## Students

| Field Name  | Type    |
| ----------- | ------- |
| student_id  | Integer |
| name        | String  |
| register_no | String  |
| course      | String  |
| department  | String  |

## Certificates

| Field Name       | Type    |
| ---------------- | ------- |
| certificate_id   | Integer |
| student_id       | Integer |
| certificate_name | String  |
| issue_date       | Date    |
| hash_value       | String  |
| qr_code          | String  |

## Verification_Logs

| Field Name        | Type    |
| ----------------- | ------- |
| verification_id   | Integer |
| certificate_id    | Integer |
| verifier_name     | String  |
| verification_date | Date    |
| status            | String  |

## Blockchain_Records

| Field Name       | Type     |
| ---------------- | -------- |
| record_id        | Integer  |
| certificate_id   | Integer  |
| transaction_hash | String   |
| block_number     | Integer  |
| timestamp        | DateTime |
