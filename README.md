<p align="center">
  <img src="banner.png" alt="Secrets Management & Encryption with AWS KMS + Secrets Manager" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-KMS-F2C879?style=for-the-badge&logo=amazonaws&logoColor=white&labelColor=0A0F1E" />
  <img src="https://img.shields.io/badge/Amazon-S3-38BDF8?style=for-the-badge&logo=amazons3&logoColor=white&labelColor=0A0F1E" />
  <img src="https://img.shields.io/badge/Amazon-RDS-2DD4BF?style=for-the-badge&logo=amazonrds&logoColor=white&labelColor=0A0F1E" />
  <img src="https://img.shields.io/badge/Secrets-Manager-F2C879?style=for-the-badge&labelColor=0A0F1E" />
  <img src="https://img.shields.io/badge/IAM-Security-38BDF8?style=for-the-badge&logo=amazoniam&logoColor=white&labelColor=0A0F1E" />
</p>

<h1 align="center">🔐 Secrets Management & Encryption with AWS KMS + Secrets Manager</h1>

<p align="center">
  A hands-on cloud security project demonstrating <b>encryption at rest</b>, <b>self-managed encryption keys</b>,<br>
  and <b>automated credential rotation</b> — the same patterns required for PCI-DSS, HIPAA, and SOC 2 compliance.
</p>

<p align="center">
  <a href="#-what-this-project-demonstrates">Overview</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-build-walkthrough--screenshots">Walkthrough</a> •
  <a href="#-key-concept-envelope-encryption">Key Concept</a> •
  <a href="#-compliance-relevance">Compliance</a>
</p>

---

## 📌 What This Project Demonstrates

Encrypting data is only half of cloud security — the harder, more interesting half is **key management**: controlling who can use an encryption key, rotating it automatically, and making sure application credentials are never hardcoded anywhere.

This project builds a complete, working example of that discipline on real AWS infrastructure:

- A **customer-managed KMS key** — not an AWS default key — with a defined key policy and automatic annual rotation
- **Envelope encryption** applied consistently across S3 and RDS
- An **S3 bucket** that encrypts every object by default and actively denies insecure (non-HTTPS) requests
- An **RDS database** with encrypted storage
- **AWS Secrets Manager** storing database credentials, with a Lambda-backed rotation schedule so the password changes automatically every 30 days — with zero application downtime and zero hardcoded secrets

> If you can explain *why* a customer-managed key matters, *how* envelope encryption actually works, and *how* rotation removes hardcoded credentials — you can explain this project in an interview. That's the goal here.

---

## 🛠️ Tech Stack

| Service | What It Is | Why It's Here |
|---|---|---|
| **AWS KMS** (Key Management Service) | Creates and manages cryptographic keys | Full control over who can encrypt/decrypt data, plus automatic key rotation — instead of relying on AWS's default managed keys |
| **Amazon S3** | Object storage | Stores files with default server-side encryption (SSE-KMS) and a bucket policy that blocks any non-HTTPS access |
| **Amazon RDS** | Managed relational database (MySQL/PostgreSQL) | Runs a database without manual server maintenance, with encryption enabled at the storage layer |
| **AWS Secrets Manager** | Secure secret storage with automatic rotation | Stores the database's master credentials and rotates them on a schedule via an AWS-managed Lambda function |
| **AWS IAM** | Identity & access management | Controls exactly which users/roles can use the KMS key and access other resources |
| **AWS CloudShell** | Browser-based terminal | Used to run AWS CLI commands (bucket policy application, upload tests) with zero local setup |

---

## 🏗️ Architecture

<p align="center">
  <img src="architecture-diagram.png" alt="Architecture diagram showing IAM, KMS, S3, RDS, Secrets Manager, and the rotation Lambda" width="100%">
</p>

**Flow summary:**
1. An IAM user/role authenticates and requests access to resources
2. The **KMS customer-managed key** performs envelope encryption for S3, RDS, and Secrets Manager — each service gets its own encrypted data key, all ultimately protected by the single CMK
3. RDS credentials are handed off to **Secrets Manager**, which stores them encrypted
4. A **Lambda function**, fully managed by AWS, rotates the database password every 30 days
5. The client/application never stores a password — it calls `GetSecretValue()` at runtime to fetch the current credential

---

## 🧭 Build Walkthrough & Screenshots

### 1️⃣ Create a Customer-Managed KMS Key + Enable Rotation
A symmetric KMS key was created with a scoped key policy, and automatic annual rotation was enabled.

<img src="screenshots/01-kms-key-created-rotation-enabled.png" width="85%">

---

### 2️⃣ Apply an S3 Bucket Policy Enforcing HTTPS-Only Access
A bucket policy was written and applied via the AWS CLI (through CloudShell) to deny any request made over plain HTTP, and the default bucket encryption was set to SSE-KMS.

<img src="screenshots/02-s3-bucket-policy-applied.png" width="85%">

---

### 3️⃣ Verify Encrypted Upload Succeeds
A test file was uploaded over HTTPS and confirmed to succeed — proving the policy allows legitimate encrypted traffic while blocking insecure requests.

<img src="screenshots/03-s3-upload-verified-encrypted.png" width="85%">

---

### 4️⃣ Provision the RDS Database
A MySQL instance (`db.t4g.micro`) was launched in a private subnet with no public access.

<img src="screenshots/04-rds-database-created.png" width="85%">

---

### 5️⃣ Confirm Storage Encryption Is Enabled
The database's primary storage was verified as encrypted, backed by a KMS key.

<img src="screenshots/05-rds-storage-encryption-enabled.png" width="85%">

---

### 6️⃣ Enable Automatic Secret Rotation
The RDS master credentials, stored in Secrets Manager, were configured to rotate automatically every 30 days via an AWS-managed Lambda function — confirmed with a successful on-demand rotation test.

<img src="screenshots/06-secrets-manager-rotation-enabled.png" width="85%">

---

## 🧠 Key Concept: Envelope Encryption

Rather than encrypting bulk data directly with the KMS key, AWS uses the KMS key to encrypt a smaller, per-object **data key** — and that data key encrypts the actual data (an S3 object, an RDS storage volume). This means:

- The KMS key itself is never exposed to bulk data operations
- Encryption/decryption at scale stays fast, since only small data keys pass through KMS
- Every access to a data key is logged and auditable via AWS CloudTrail

This is the pattern underlying encryption across nearly every AWS storage and database service.

---

## 📚 Compliance Relevance

| Standard | Relevant Control | How This Project Addresses It |
|---|---|---|
| **PCI-DSS** | Req. 3 — Protect stored cardholder data<br>Req. 4 — Encrypt transmission | KMS-encrypted storage (S3, RDS) + HTTPS-only bucket policy |
| **HIPAA** | §164.312(a)(2)(iv) — Encryption/decryption of ePHI | Customer-managed key controlling all encryption operations |
| **SOC 2** | CC6.1 — Logical access controls | IAM-scoped key policy + automatic credential rotation |

---

## 🧹 Cleanup

All resources were deleted after verification to avoid ongoing AWS charges:

- [x] RDS instance deleted (no final snapshot)
- [x] Secrets Manager secret deleted
- [x] S3 bucket emptied and deleted
- [x] KMS key scheduled for deletion (7-day mandatory waiting period)

---

## 🎯 What I Learned

- How to create and manage a **customer-managed KMS key**, including key policies and automatic rotation
- How **envelope encryption** works across S3, RDS, and other AWS services
- How to enforce encryption and HTTPS-only access through **S3 bucket policies**
- How **Secrets Manager** eliminates hardcoded credentials via scheduled, Lambda-backed rotation
- Real debugging experience: resolving **region mismatches** between a KMS key and dependent resources, fixing IAM policy condition logic (`StringNotEquals` vs. `StringNotEqualsIfExists`), and correcting malformed JSON bucket policies

---

<p align="center">
  <sub>Built as a hands-on cloud security project · AWS Free Tier + customer-managed KMS</sub>
</p>
