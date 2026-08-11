---
id: 'db-security-encryption-auditing'
title: 'Database Security, Encryption & Auditing'
level: 'Advanced'
forest: 'Databases'
tree: 'Data Operations'
branch: 'Security & Migration'
---

# Database Security, Encryption & Auditing

**Level:** Advanced
**Tree:** [Data Operations](../README.md)
**Branch:** [Security & Migration](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Database security operates in layers: network (restricting who can even reach the listener port via firewalls, private endpoints, and VPC/VNet isolation), authentication (verifying identity - ideally via centralized identity providers like Active Directory/Entra ID or IAM roles rather than local database logins), authorization (least-privilege role-based access control, granting only the specific permissions a principal needs on specific objects), and auditing (recording who did what, when, for both compliance and forensics).

**Encryption** applies at three stages. Encryption in transit (TLS/SSL between client and server) prevents network eavesdropping and must be enforced, not merely available - many engines default to allowing unencrypted connections unless explicitly forced (require_secure_transport in MySQL, ssl enforcement in PostgreSQL's pg_hba.conf, Encrypt=True/TrustServerCertificate settings in SQL Server clients). Encryption at rest (Transparent Data Encryption/TDE in SQL Server and Oracle, pgcrypto or filesystem/disk-level encryption in PostgreSQL, InnoDB tablespace encryption in MySQL) protects data files, backups, and logs from being read if physical media or backup files are stolen, using a key hierarchy where a database encryption key is itself protected by a master key stored in a dedicated key management service (Azure Key Vault, AWS KMS, HashiCorp Vault) rather than alongside the data. Column-level or application-level encryption (Always Encrypted in SQL Server, client-side encryption libraries) additionally protects specific sensitive fields (SSNs, payment data) such that even a DBA with full database access cannot read the plaintext, addressing insider-threat and compliance scenarios TDE alone does not cover.

**Auditing** ranges from native engine audit features (SQL Server Audit, PostgreSQL's pgaudit extension, MySQL Enterprise Audit) that log DDL/DML/login events to external SIEM integration for centralized correlation and alerting. Row-level security and dynamic data masking add further defense-in-depth, restricting or obscuring data returned to specific roles without requiring separate views or application logic per role. Regulatory frameworks (PCI-DSS, HIPAA, GDPR, SAMA/NCA in the Saudi context) typically mandate specific combinations of these controls, making security design a compliance-mapping exercise as much as a technical one.

## Architecture and flow

```mermaid
flowchart TD
  CLI[Client] -->|TLS enforced| NET[Network Layer - Firewall / Private Endpoint]
  NET --> AUTH{Authentication - AD/Entra ID/IAM}
  AUTH -->|verified identity| AUTHZ[Authorization - RBAC, Least Privilege Roles]
  AUTHZ --> DATA[(Database)]
  DATA -->|TDE| DISK[Encrypted Data Files / Backups]
  DISK --> KMS[Key Management Service - Key Vault/KMS/Vault]
  DATA -->|column encryption| SENS[Sensitive Columns - Always Encrypted]
  DATA --> AUD[Audit Log - DDL/DML/Login Events]
  AUD --> SIEM[SIEM / Central Log Analytics]
  DATA -->|RLS / masking| VIEW[Role-Filtered / Masked Results]
```

## Commands

### Command 1

SQL Server: enable Transparent Data Encryption on a database after creating a database encryption key protected by a certificate or asymmetric key from Key Vault.

```text
ALTER DATABASE AppDB SET ENCRYPTION ON;
```

### Command 2

MySQL: verify whether unencrypted connections are being rejected at the server level, closing a common in-transit encryption gap.

```text
SHOW VARIABLES LIKE 'require_secure_transport';
```

### Command 3

PostgreSQL: enable the pgaudit extension and configure it to log all write and DDL statements for compliance auditing.

```text
CREATE EXTENSION pgaudit; ALTER SYSTEM SET pgaudit.log = 'write, ddl';
```

### Command 4

Grant a narrowly scoped, least-privilege permission to a role rather than to individual users, standard RBAC hygiene.

```text
GRANT SELECT ON schema.table TO ROLE readonly_role;
```

### Command 5

SQL Server: check encryption state and percent complete for TDE across all databases on the instance.

```text
SELECT * FROM sys.dm_database_encryption_keys;
```

## Automation scripts

### audit_privileged_access.sql

```sql
-- PostgreSQL: report all roles with superuser or elevated privileges, and any recent DDL from pgaudit-style logging table.
-- Run periodically as part of an access-review process.

-- Part 1: List all roles with superuser, createrole, or createdb privileges
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb, rolcanlogin, rolvaliduntil
FROM pg_roles
WHERE rolsuper OR rolcreaterole OR rolcreatedb
ORDER BY rolsuper DESC, rolname;

-- Part 2: List table-level grants to non-owner roles, flagging overly broad ALL PRIVILEGES grants
SELECT grantee, table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee NOT IN ('postgres', 'PUBLIC')
  AND privilege_type = 'ALL'
ORDER BY grantee, table_schema, table_name;

-- Part 3: Roles that can log in but have never had their password rotated (requires a tracking table in real deployments)
SELECT rolname, rolvaliduntil
FROM pg_roles
WHERE rolcanlogin AND (rolvaliduntil IS NULL OR rolvaliduntil > now() + interval '1 year');
```

## Lab

**Objective:** Configure encryption in transit, encryption at rest, least-privilege RBAC, and native auditing on a local PostgreSQL or SQL Server instance.

### Steps

1. Generate a self-signed TLS certificate and configure the database server to require encrypted connections (ssl=on plus hostssl entries in pg_hba.conf for PostgreSQL, or force encryption in SQL Server Configuration Manager).
2. Attempt an unencrypted connection and confirm it is rejected once enforcement is enabled.
3. Enable encryption at rest: TDE for SQL Server (create a master key, certificate, database encryption key, then ALTER DATABASE SET ENCRYPTION ON) or filesystem-level encryption for a PostgreSQL data directory.
4. Create two roles: app_readonly (SELECT only on specific tables) and app_readwrite (SELECT/INSERT/UPDATE on specific tables) - never grant broad ALL PRIVILEGES.
5. Create a test user assigned only to app_readonly and confirm an INSERT attempt fails with a permissions error while SELECT succeeds.
6. Enable native auditing (pgaudit for PostgreSQL, SQL Server Audit with a server audit specification) and configure it to capture DDL and permission changes.
7. Perform a schema change (CREATE TABLE) and a permission grant, then confirm both appear in the audit log with the correct principal and timestamp.
8. Implement a simple dynamic data mask or row-level security policy on a sensitive column/table and confirm a low-privilege role sees masked/filtered data while an admin role sees the real data.

### Validation

An unencrypted connection attempt is refused once enforcement is active; an encrypted connection succeeds.,sys.dm_database_encryption_keys (or the PostgreSQL equivalent check) confirms encryption is active and complete.,The read-only test user's INSERT attempt fails with an explicit permission-denied error while SELECT succeeds.,The audit log contains an entry for the CREATE TABLE and GRANT statements with correct principal, timestamp, and statement text.,The row-level security or masking policy correctly hides/obscures data for the restricted role while leaving it visible to the privileged role.

## Operational automation

### Automating database security operations

- **Continuous configuration compliance:** scheduled scripts (like audit_privileged_access.sql) run weekly, diffing actual role/grant state against a documented least-privilege baseline in Git, flagging any drift for review.
- **Encryption enforcement gates:** infrastructure-as-code (Terraform/Bicep) provisions new databases with TDE and TLS enforcement enabled by default, and a CI/CD policy check blocks deployment of any database resource where encryption settings were omitted or disabled.
- **Automated audit log shipping:** forward native audit logs (SQL Server Audit files, pgaudit output, MySQL Enterprise Audit) continuously to a central SIEM (Sentinel, Splunk, ELK) with alert rules for anomalous patterns - privilege escalation grants, mass SELECT from sensitive tables, or logins from unexpected locations.
- **Secret and key rotation automation:** integrate with a KMS (Key Vault, AWS KMS, HashiCorp Vault) to rotate TDE master keys, database credentials, and TLS certificates on a schedule without manual intervention, with automated validation that rotation did not break connectivity.
- **Access review automation:** quarterly scripted exports of all role memberships and grants routed to data/system owners for sign-off, closing the loop on entitlement creep from ad hoc grants made during incidents.

## Troubleshooting

### Scenario 1: TDE is enabled but backup files taken before encryption was turned on are still readable as plaintext.

**Likely cause:** Encryption at rest only protects data written after encryption is enabled going forward; historical backup files created prior to that change retain their original unencrypted state.

**Resolution:** Take a fresh full backup after enabling TDE, securely delete (not just remove references to) old unencrypted backup files per data retention policy, and audit backup storage locations for any other unencrypted historical copies.

### Scenario 2: Application performance degrades noticeably after enabling encryption in transit.

**Likely cause:** TLS handshake and per-packet encryption overhead is non-trivial for very high-throughput, latency-sensitive workloads, especially without connection pooling (each new connection pays the full handshake cost).

**Resolution:** Ensure connection pooling is used so TLS handshake cost is amortized across many queries rather than paid per-query, verify the server/driver is using session resumption where supported, and benchmark actual overhead (often a few percent, not the double-digit regression sometimes assumed) before treating it as a blocker to a security requirement.

### Scenario 3: A least-privilege rollout breaks application functionality that used to work under a broad admin account.

**Likely cause:** The application was relying on implicit permissions from an overly broad role (db_owner, or GRANT ALL) that were never explicitly enumerated, so the new least-privilege role is missing specific permissions the application actually needs (e.g., EXECUTE on a stored procedure, or CREATE TEMPORARY TABLE).

**Resolution:** Use the database's permission-tracing/audit capability in a staging environment to capture every distinct permission the application exercises under its old broad role during a full functional test pass, then grant exactly that enumerated set to the new least-privilege role.

### Scenario 4: Audit logging is enabled but the log volume is overwhelming storage and making review impractical.

**Likely cause:** Auditing was configured too broadly (e.g., logging every SELECT on every table) rather than scoped to the events that actually matter for compliance and security (DDL, permission changes, access to specifically sensitive tables).

**Resolution:** Scope audit policies to high-value events - schema changes, privilege grants, access to tables containing regulated data - rather than blanket read auditing, and route logs to a system built for high-volume ingestion and retention (SIEM/log analytics) rather than local disk.

### Scenario 5: A compliance audit finds that a decommissioned employee's database login still has active access.

**Likely cause:** Database logins were created independently of the centralized identity provider (local SQL logins/MySQL users instead of AD/Entra ID-integrated authentication), so HR-driven account deactivation never propagated to the database layer.

**Resolution:** Migrate authentication to centralized identity (Windows/Entra ID authentication for SQL Server, LDAP/SSO integration for PostgreSQL/MySQL where supported) so account lifecycle is managed in one place, and where local accounts must remain, add them to the same joiner-mover-leaver access review process as everything else.

## Interview questions

### 1. Explain the three layers where database encryption applies and what each protects against.

Encryption in transit (TLS between client and server) protects against network eavesdropping and man-in-the-middle attacks on data moving over the wire. Encryption at rest (TDE, tablespace/filesystem encryption) protects against theft or improper access to physical storage media, data files, and backups - if a disk or backup file is stolen, it's unreadable without the key. Column/application-level encryption (Always Encrypted, client-side encryption) protects against insider threats and even fully privileged database access, since data is encrypted before it reaches the server and decrypted only in the trusted client application, meaning even a DBA with full server access sees only ciphertext.

### 2. Why is TDE alone often insufficient for regulatory compliance around sensitive fields like SSNs or payment data?

TDE protects data at the storage layer, but once the database is running, any principal with sufficient read permissions (including a DBA, or an attacker who compromises the application's database credentials) sees plaintext through a normal query. It does not protect against insider threats, compromised application credentials, or over-privileged access. Column-level or application-layer encryption (like SQL Server's Always Encrypted, which encrypts and decrypts entirely within the client driver) closes that gap by ensuring the database engine itself never has access to the plaintext, satisfying stricter compliance requirements that specifically call out data-in-use protection.

### 3. What is the principle of least privilege in a database context, and why is role-based access preferred over per-user grants?

Least privilege means every principal (user, application, service) is granted only the specific permissions on specific objects required for its function - not broad roles like db_owner or ALL PRIVILEGES 'to be safe.' Role-based access groups permissions into reusable roles (readonly, readwrite, app_service) and assigns users/applications to those roles, rather than granting permissions individually to each user, which makes access auditable (review the role definition, not hundreds of individual grants), consistent (everyone in a role has identical access), and easy to revoke (remove from role) during offboarding.

### 4. How would you design database auditing to satisfy a compliance requirement without drowning the team in log noise?

Scope auditing to events with actual security or compliance significance - schema changes (DDL), permission and role changes, authentication failures, and access to tables specifically classified as containing regulated data - rather than logging every SELECT across the entire database, which generates enormous volume with low signal. Route the scoped audit output to a centralized SIEM with alert rules for specific risky patterns (privilege escalation, bulk export of sensitive tables, off-hours access), and retain raw logs per the regulatory retention period while keeping day-to-day review focused on actionable alerts rather than raw log volume.

### 5. A database needs to satisfy both internal analysts (who need real customer data for fraud investigation) and external reporting users (who should never see PII). How would you architect this with one underlying table?

Use row-level security and/or dynamic data masking rather than maintaining separate duplicated tables. Dynamic data masking can be applied to PII columns so that unprivileged roles see masked/redacted values (partial SSN, obfuscated email) while a privileged fraud-investigation role, granted an explicit UNMASK-equivalent permission, sees the real data - both querying the same physical table, avoiding data duplication and synchronization risk, with the masking/RLS policy itself becoming the auditable, centrally managed security control rather than relying on per-application logic to redact data inconsistently.

## Certification alignment

- CISSP Domain 3 - Security Architecture and Engineering: cryptography for data at rest/in transit
- DP-300 - Implement security for Azure SQL solutions (TDE, Always Encrypted, auditing)
- AWS Certified Database Specialty - security and compliance domain
- CompTIA Security+ - data protection and access control fundamentals

## References

- Microsoft Learn: Transparent Data Encryption (TDE) and Always Encrypted overview
- pgaudit extension documentation - github.com/pgaudit/pgaudit
- OWASP Database Security Cheat Sheet - cheatsheetseries.owasp.org
- PCI Security Standards Council - PCI-DSS requirements for data protection

## Suggested video search

database security encryption at rest in transit auditing best practices

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
