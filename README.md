# EXPERIMENT 4: Asset-Oriented Risk Assessment of Storage Assets in AWS and Azure

## Objective

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and overall risk level.

## 1. Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:

   - Bucket name
   - AWS Region
   - Number and type of objects

**Screenshot:** S3 Bucket Overview

<img width="1917" height="912" alt="Screenshot 2026-12-02 210852" src="https://github.com/user-attachments/assets/eea2467d-1f96-48d9-94cd-6a34f5c1d9cb" />




## Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Navigate to the **Permissions** tab.
3. Locate **Block public access (bucket settings)**.
4. Check the **Block all public access** setting.

### Record

| Configuration | Assessment |
|---|---|
| ON | Secure configuration against public access |
| OFF | Potential public-access risk; requires further investigation |

**Screenshot:** Block Public Access Settings

<img width="1900" height="908" alt="Screenshot 2026-12-02 211022" src="https://github.com/user-attachments/assets/a4b50098-7974-45eb-a301-0a9e0817b05b" />



## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record its current status:

   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning

<img width="1901" height="911" alt="Screenshot 2026-12-02 211128" src="https://github.com/user-attachments/assets/d44335df-9149-4f31-bfa4-81790702d5d9" />




## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption

<img width="1897" height="912" alt="Screenshot 2026-12-02 211512" src="https://github.com/user-attachments/assets/dfd1ec19-65a7-4409-8f16-dc11c8cfe281" />



## Step 6: Check Bucket Policy

1. Navigate to the **Permissions** tab.
2. Locate the **Bucket policy** section.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy Section

<img width="1896" height="908" alt="Screenshot 2026-12-02 211826" src="https://github.com/user-attachments/assets/bdf94aba-2e09-47de-8c0b-b3b2641f85e1" />



## Step 7: Check Object Ownership and ACL

1. In the **Permissions** tab, locate **Object Ownership**.
2. Record the current configuration.

### Common Secure Configuration: Bucket Owner Enforced

This configuration means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

**Screenshot:** Object Ownership

<img width="1897" height="912" alt="Screenshot 2026-12-02 212546" src="https://github.com/user-attachments/assets/d79e4431-252d-4eec-b49b-1acd0c41fe80" />



## Step 8: Check Server Access Logging

1. Navigate to the **Properties** tab.
2. Locate **Server access logging**.
3. Record whether it is:

   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging

<img width="1901" height="911" alt="Screenshot 2026-12-02 212826" src="https://github.com/user-attachments/assets/acad5193-038e-48f6-ac09-93ec9cf0f625" />



---

## RESULT

Thus, asset-oriented risk assessment was successfully performed on AWS S3 cloud storage by identifying potential vulnerabilities and evaluating security risks based on their likelihood and impact. Security controls such as access restrictions, encryption, versioning, and logging help protect cloud storage assets from unauthorized access, data loss, and security threats.

