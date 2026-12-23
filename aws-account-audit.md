# Lab: AWS Account Audit -- Unused Resources, IAM Access Review และ Excessive Permissions

**ประเภท:** Standalone Hands-on Lab\
**ระดับ:** Intermediate\
**เวลาแนะนำ:** 4--6 ชั่วโมง\
**เป้าหมาย:** ตรวจสอบ AWS Account เพื่อค้นหา Identity, Credentials, Roles,
Policies และ Permissions ที่ไม่ได้ใช้งานหรือมีสิทธิ์เกินความจำเป็น โดยใช้ทั้ง AWS
Native Tools และ Open-source Tools

------------------------------------------------------------------------

## 1. Learning Objectives

เมื่อจบ Lab ผู้เรียนจะสามารถ:

1.  ตรวจสอบ AWS Account และยืนยันตัวตนของผู้ตรวจสอบได้
2.  สร้าง Credential Report เพื่อค้นหา IAM User และ Access Key ที่ไม่ใช้งาน
3.  ตรวจสอบ Last Accessed Information ของ IAM User, Role และ Policy
4.  ใช้ IAM Access Analyzer -- Unused Access ตรวจหา Unused Roles,
    Credentials และ Permissions
5.  ตรวจสอบ IAM Policies ที่มีสิทธิ์กว้าง เช่น `Action: "*"` หรือ `Resource: "*"`
6.  ใช้ AWS Config, CloudTrail และ IAM Console เป็นหลักฐานประกอบ
7.  ใช้ Prowler ตรวจสอบ Security Posture ของ AWS Account
8.  ใช้ Cloudsplaining วิเคราะห์ Excessive Permissions และความเสี่ยงด้าน
    Privilege Escalation
9.  ใช้ Parliament ตรวจสอบรูปแบบและข้อผิดพลาดของ IAM Policy
10. จัดทำ Audit Report, Risk Register และ Remediation Plan
    โดยไม่เปลี่ยนแปลงระบบโดยพลการ

## 2. Scope และข้อควรระวัง

> **สำคัญ:** Lab นี้เป็นการตรวจสอบแบบ Read-only เป็นหลัก ห้ามปิด Access Key, ลบ
> User/Role, Detach Policy หรือแก้ไข Permission ในระหว่างการเก็บข้อมูล
> เว้นแต่ได้รับอนุมัติจากเจ้าของ Account และผ่าน Change Management แล้ว

-   ทำงานเฉพาะ AWS Account ที่ได้รับอนุญาต
-   ใช้ AWS Profile หรือ IAM Identity Center Session ของผู้ตรวจสอบ
-   ห้ามใช้ Root User ทำ Audit ประจำวัน
-   ห้ามนำ Access Key, Secret, Session Token หรือข้อมูล Credential Report
    ไปเผยแพร่
-   เก็บผลลัพธ์ในเครื่องที่เข้ารหัสดิสก์และจำกัดสิทธิ์การเข้าถึง
-   IAM Last Accessed ไม่ใช่หลักฐานสมบูรณ์ของการใช้งานทั้งหมด ต้องพิจารณาข้อจำกัดและ
    CloudTrail ประกอบ
-   การไม่มีการใช้งานในช่วง 90 วันไม่ได้หมายความว่า Identity นั้นลบได้ทันที เช่น
    Break-glass, DR, Seasonal workload หรือ Role ที่ใช้ปีละครั้ง
-   บริการบางรายการมีค่าใช้จ่าย เช่น IAM Access Analyzer Unused Access, AWS
    Config, CloudTrail Data Events และ Prowler Cloud (หากเลือกใช้บริการ
    Cloud) ตรวจสอบราคาและเปิดใช้งานตามนโยบาย

## 3. Lab Architecture และ Audit Workflow

``` text
Auditor Workstation
       |
       | AWS SSO / Temporary Credentials
       v
AWS Audit Role (Read-only)
       |
       +-----------------------------+
       |                             |
       v                             v
AWS Native Audit Tools         Open-source Tools
       |                             |
       +-- IAM Credential Report     +-- Prowler
       +-- IAM Last Accessed         +-- Cloudsplaining
       +-- IAM Access Analyzer       +-- Parliament
       +-- AWS Config                |
       +-- CloudTrail                |
       |                             |
       +-------------+---------------+
                     |
                     v
              Audit Evidence
                     |
                     v
          Findings / Risk Register
                     |
                     v
          Owner Review & Approval
                     |
                     v
          Controlled Remediation
```

## 4. Prerequisites

### 4.1 Workstation

ติดตั้งเครื่องมือดังต่อไปนี้:

-   AWS CLI v2
-   Python 3.10+ (แนะนำ)
-   `pip` และ `venv`
-   `jq`
-   Git
-   Prowler
-   Cloudsplaining
-   Parliament

macOS (Homebrew):

``` bash
brew install awscli jq python git
```

Ubuntu/Debian (ตัวอย่าง):

``` bash
sudo apt-get update
sudo apt-get install -y unzip jq python3 python3-venv python3-pip git
```

ติดตั้ง AWS CLI v2 ตามคู่มือ AWS หาก Package Manager มีเวอร์ชันเก่า

ตรวจสอบ:

``` bash
aws --version
python3 --version
jq --version
git --version
```

### 4.2 AWS Audit Identity

ควรใช้ IAM Identity Center Permission Set หรือ IAM Role สำหรับ Audit
โดยไม่ใช้ Static Access Key ระยะยาว

สิทธิ์ที่ต้องพิจารณาให้ผู้ตรวจสอบ:

-   `iam:GenerateCredentialReport`
-   `iam:GetCredentialReport`
-   `iam:ListUsers`
-   `iam:ListRoles`
-   `iam:ListPolicies`
-   `iam:ListAttachedUserPolicies`
-   `iam:ListAttachedRolePolicies`
-   `iam:ListUserPolicies`
-   `iam:ListRolePolicies`
-   `iam:ListAccessKeys`
-   `iam:GetAccessKeyLastUsed`
-   `iam:GenerateServiceLastAccessedDetails`
-   `iam:GetServiceLastAccessedDetails`
-   `iam:GetAccountAuthorizationDetails`
-   `access-analyzer:ListAnalyzers`
-   `access-analyzer:ListFindingsV2` (สำหรับ Unused Access Findings)
-   `access-analyzer:GetFindingV2`
-   `config:DescribeConfigRules`
-   `config:GetComplianceDetailsByConfigRule`
-   `cloudtrail:LookupEvents`
-   `sts:GetCallerIdentity`

สิทธิ์จริงขึ้นอยู่กับวิธี Audit และ AWS Service ที่ตรวจสอบ ผู้ดูแลต้องออกแบบ Read-only
Policy ที่เหมาะสมก่อนเริ่ม

สำหรับ Prowler เอกสารปัจจุบันแนะนำ AWS Managed Policies `SecurityAudit` และ
`ViewOnlyAccess` และอาจต้องมี Read-only Additions Policy สำหรับบาง Checks
ให้ตรวจสอบรายการสิทธิ์จากเอกสาร Prowler เวอร์ชันที่จะติดตั้ง

**ไม่ควรแนบ `AdministratorAccess` ให้ Auditor หรือ Scanner**

### 4.3 ตั้งค่า AWS Profile

ตัวอย่างใช้ IAM Identity Center:

``` bash
aws configure sso
aws sso login --profile audit
```

ตรวจสอบ Identity:

``` bash
aws sts get-caller-identity --profile audit
```

ตรวจสอบ Region:

``` bash
aws configure get region --profile audit
```

กำหนด Profile สำหรับคำสั่งต่อไปนี้:

``` bash
export AWS_PROFILE=audit
export AWS_REGION=ap-southeast-1
```

PowerShell:

``` powershell
$env:AWS_PROFILE = "audit"
$env:AWS_REGION = "ap-southeast-1"
```

ตรวจสอบอีกครั้ง:

``` bash
aws sts get-caller-identity
```

บันทึก Account ID, ARN ของผู้ตรวจสอบ, วันที่และเวลาที่เริ่ม Audit ลงใน Audit Notes

### 4.4 สร้างโฟลเดอร์เก็บหลักฐาน

``` bash
mkdir -p aws-account-audit/{evidence/native,evidence/opensource,reports,working}
chmod 700 aws-account-audit
cd aws-account-audit
```

บน Windows ให้สร้างโฟลเดอร์ด้วย File Explorer หรือ PowerShell และจำกัด NTFS
permissions ให้เฉพาะผู้ตรวจสอบ

------------------------------------------------------------------------

# Part A -- AWS Native Tools

## Lab 1: ตรวจสอบ IAM Users, Roles และ Credentials

### Objective

รวบรวมรายการ IAM Users, Roles, Access Keys และ Credential Status เพื่อค้นหา
Identity ที่ไม่ใช้งานหรือมี Credential ที่ไม่สอดคล้องกับนโยบาย

### Step 1.1 ตรวจสอบ Account และผู้ตรวจสอบ

``` bash
aws sts get-caller-identity --output json \
  > evidence/native/caller-identity.json
```

ตรวจสอบข้อมูล:

``` bash
cat evidence/native/caller-identity.json
```

ตรวจสอบว่า Account ID ตรงกับ Account ที่ได้รับอนุญาต หากไม่ตรงให้หยุดทันที

### Step 1.2 Export รายการ IAM Users

``` bash
aws iam list-users --output json \
  > evidence/native/iam-users.json
```

ดูรายชื่อ:

``` bash
jq -r '.Users[] | [.UserName,.UserId,.CreateDate,.PasswordLastUsed] | @tsv' \
  evidence/native/iam-users.json
```

ตรวจสอบว่า:

-   User เป็นพนักงานหรือระบบใด
-   มี Owner ชัดเจนหรือไม่
-   มีการใช้งาน Console หรือ Programmatic Access หรือไม่
-   User เป็น Human User หรือ Service Account
-   มี User ที่ไม่ทราบเจ้าของหรือไม่

### Step 1.3 Export รายการ IAM Roles

``` bash
aws iam list-roles --output json \
  > evidence/native/iam-roles.json
```

แสดง Role Name, Create Date และ Path:

``` bash
jq -r '.Roles[] | [.RoleName,.Path,.CreateDate,.Arn] | @tsv' \
  evidence/native/iam-roles.json
```

แยก Role ที่เป็น Service-linked Role:

``` bash
jq -r '.Roles[] | select(.Path | startswith("/aws-service-role/")) | .RoleName' \
  evidence/native/iam-roles.json
```

**แนวทางตรวจสอบ:** อย่าลบ Service-linked Role เพียงเพราะไม่พบการใช้งานจาก
IAM Last Accessed เนื่องจากเป็น Role ที่ AWS Service
เป็นเจ้าของและมีวงจรชีวิตเฉพาะ

### Step 1.4 สร้าง IAM Credential Report

สร้าง Report:

``` bash
aws iam generate-credential-report --output json \
  > evidence/native/credential-report-generation.json
```

AWS อาจตอบสถานะ `STARTED` ให้รอสักครู่แล้วเรียกดู Report:

``` bash
aws iam get-credential-report \
  --query Content \
  --output text \
  | base64 --decode \
  > evidence/native/credential-report.csv
```

บน macOS หาก `base64 --decode` ไม่รองรับ ให้ใช้:

``` bash
aws iam get-credential-report \
  --query Content \
  --output text \
  | base64 -D \
  > evidence/native/credential-report.csv
```

บน Windows PowerShell:

``` powershell
$content = aws iam get-credential-report --query Content --output text
[IO.File]::WriteAllBytes(
  "evidence/native/credential-report.csv",
  [Convert]::FromBase64String($content)
)
```

เปิด CSV ด้วย Spreadsheet Tool ที่ได้รับอนุญาต หรือใช้ Python วิเคราะห์

### Step 1.5 ตรวจสอบ Credential Report

ตัวอย่าง Python สำหรับแสดงเฉพาะคอลัมน์ที่จำเป็น โดยไม่พิมพ์ Secret:

``` python
import csv

path = "evidence/native/credential-report.csv"

with open(path, newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print({
            "user": row.get("user"),
            "password_enabled": row.get("password_enabled"),
            "password_last_used": row.get("password_last_used"),
            "mfa_active": row.get("mfa_active"),
            "access_key_1_active": row.get("access_key_1_active"),
            "access_key_1_last_used_date": row.get("access_key_1_last_used_date"),
            "access_key_2_active": row.get("access_key_2_active"),
            "access_key_2_last_used_date": row.get("access_key_2_last_used_date"),
        })
```

ตรวจสอบประเด็นต่อไปนี้:

  ประเด็น                 สิ่งที่ต้องตรวจ
  ---------------------- --------------------------------------
  Password enabled       มี Console Password ที่ไม่จำเป็นหรือไม่
  Password last used     ไม่เคยใช้หรือไม่ได้ใช้เป็นเวลานานหรือไม่
  MFA active             User ที่มี Console Access เปิด MFA หรือไม่
  Access Key active      มี Key ที่ Active โดยไม่จำเป็นหรือไม่
  Access Key last used   Key ไม่ถูกใช้ตามช่วงเวลาที่องค์กรกำหนดหรือไม่
  Password/Key age       เกินนโยบายอายุ Credential หรือไม่

**ข้อจำกัด:** Credential Report ครอบคลุม IAM-managed credentials ตามที่ AWS
ระบุ ไม่ได้ครอบคลุม Service-specific credentials ทุกชนิด และ Access Key Last
Used อาจไม่มีข้อมูลในบางกรณี อย่าใช้ค่า `N/A` เป็นข้อสรุปเดียวว่าปลอดภัยหรือลบได้

### Step 1.6 ตรวจสอบ Access Key ราย User

ดู User ที่มี Access Key:

``` bash
aws iam list-users --query 'Users[].UserName' --output text
```

ตรวจสอบ Key ของ User รายหนึ่ง:

``` bash
aws iam list-access-keys --user-name USER_NAME
```

ตรวจสอบ Last Used ของ Key:

``` bash
aws iam get-access-key-last-used \
  --access-key-id ACCESS_KEY_ID
```

ผลลัพธ์ประกอบด้วย:

-   UserName
-   LastUsedDate
-   ServiceName
-   Region

**อย่าคัดลอก Access Key ID ลงรายงานสาธารณะ** ให้ Mask ค่า เช่น `AKIA****ABCD`

### Step 1.7 ตรวจสอบ Access Key ทุก User แบบ Read-only

ตัวอย่าง Bash + AWS CLI + jq:

``` bash
mkdir -p evidence/native/access-key-review

for user in $(aws iam list-users --query 'Users[].UserName' --output text); do
  echo "Reviewing user: $user"

  aws iam list-access-keys \
    --user-name "$user" \
    --output json \
    > "evidence/native/access-key-review/${user}.json"

  for key in $(jq -r '.AccessKeyMetadata[].AccessKeyId' \
    "evidence/native/access-key-review/${user}.json"); do

    aws iam get-access-key-last-used \
      --access-key-id "$key" \
      --output json \
      > "evidence/native/access-key-review/${key}-last-used.json"
  done
done
```

คำสั่งนี้อ่าน Metadata เท่านั้น ไม่ได้ปิดหรือลบ Access Key

### Expected Result

ได้หลักฐาน:

-   `iam-users.json`
-   `iam-roles.json`
-   `credential-report.csv`
-   Access Key Last Used Reports

สร้างรายการ Identity ที่ต้องให้เจ้าของระบบยืนยันเพิ่มเติม

------------------------------------------------------------------------

## Lab 2: ตรวจสอบ Unused Roles และ Unused Permissions ด้วย IAM Access Analyzer

### Objective

ใช้ IAM Access Analyzer -- Unused Access วิเคราะห์ Role, User Credentials
และ Permissions ที่ไม่ได้ถูกใช้งานตาม Tracking Period

### Step 2.1 เข้า AWS Console

1.  Login ด้วย Audit Identity
2.  เปิด IAM Console
3.  เลือก **Access Analyzer**
4.  เปิด **Analyzer settings**
5.  เลือก **Create analyzer**
6.  ใน Analysis เลือก **Principal analysis -- Unused access**
7.  ตั้งชื่อ เช่น `account-unused-access-audit`
8.  กำหนด Tracking period เช่น 90 วัน
9.  เลือก Current account หรือ Organization ตามขอบเขต Audit
10. กำหนด Exclusion Tags หากมี Service Account หรือ Break-glass Role
    ที่ต้องแยกตรวจ
11. Review แล้ว Create analyzer

Unused Access Analyzer มีค่าใช้จ่ายตามจำนวน IAM Users และ Roles
ที่วิเคราะห์ต่อเดือน ควรตรวจสอบราคาและอนุมัติก่อนเปิดใช้งาน

### Step 2.2 รอ Analyzer ประมวลผล

หลังสร้าง Analyzer อาจต้องใช้เวลาจึงจะแสดง Findings

1.  เปิด IAM \> Access Analyzer \> Unused access
2.  เลือก Analyzer ที่สร้าง
3.  ตรวจสอบ Summary
4.  ตรวจสอบ Findings ตามประเภท

ประเภท Finding ที่ควรตรวจ:

-   Unused role
-   Unused access key
-   Unused password
-   Unused permission

### Step 2.3 วิเคราะห์ Unused Role

เปิด Finding ประเภท Unused role แล้วบันทึก:

-   Role Name / ARN
-   Account ID
-   Tracking Period
-   Last Activity
-   Attached Policies
-   Trust Policy
-   Resource ที่อาจ Assume Role นี้ได้
-   Application/Service Owner

ตรวจสอบ Trust Relationship เพิ่มเติม:

1.  เปิด IAM \> Roles
2.  เลือก Role ที่ต้องการตรวจ
3.  เปิด Trust relationships
4.  ตรวจสอบ Principal
5.  ตรวจสอบ `sts:AssumeRole` และ Condition
6.  ตรวจสอบว่า Role ถูกใช้โดย EC2, Lambda, ECS, EKS, CI/CD หรือ AWS Service
    ใดหรือไม่

**อย่าลบ Role ที่ไม่ Active ทันที** เพราะอาจเป็น Disaster Recovery, Scheduled
Job, Infrequent Batch หรือ Role ที่ใช้งานเฉพาะช่วงสิ้นเดือน/สิ้นปี

### Step 2.4 วิเคราะห์ Unused Permissions

เปิด Finding ประเภท Unused permission:

1.  ตรวจสอบ IAM Entity
2.  ตรวจสอบ Policy ที่ให้ Permission
3.  ตรวจสอบ Service/Action ที่ไม่ได้ใช้
4.  ตรวจสอบ Recommendation จาก Access Analyzer
5.  เปรียบเทียบกับ Application Design และ CloudTrail
6.  ส่งรายการให้ Owner ยืนยัน

แนวทางที่ควรพิจารณา:

-   ถอด Policy ที่ไม่จำเป็น
-   จำกัด Action ให้เฉพาะที่ต้องใช้
-   จำกัด Resource ARN
-   เพิ่ม Condition ตามบริบท เช่น VPC, Source IP, Resource Tags
-   แยก Role ตาม Workload แทนการใช้ Role เดียวร่วมกัน

### Step 2.5 ตรวจสอบ Findings ผ่าน AWS CLI

ค้นหา Analyzer:

``` bash
aws accessanalyzer list-analyzers \
  --output table
```

ตรวจสอบ Help ของ API และ CLI Version ก่อนเรียกใช้ List Findings V2:

``` bash
aws accessanalyzer list-findings-v2 help
```

สำหรับ Unused Access Findings ให้ใช้ `list-findings-v2` และระบุ Analyzer ARN
ที่เป็น Unused Access Analyzer ตาม CLI Reference ของ Region/CLI Version
ที่ใช้งาน ตัวอย่างโครงสร้างคำสั่ง:

``` bash
aws accessanalyzer list-findings-v2 \
  --analyzer-arn "ANALYZER_ARN" \
  --output json \
  > evidence/native/unused-access-findings.json
```

หาก CLI แจ้งว่าไม่รู้จักคำสั่งหรือ Parameter ให้ตรวจสอบ AWS CLI v2 เวอร์ชันล่าสุดและ
`aws accessanalyzer list-findings-v2 help` เพราะ API สำหรับ Unused Access
ใช้ `ListFindingsV2` ไม่ใช่การนำคำสั่ง List Findings แบบเดิมมาใช้แทนโดยตรง

### Expected Result

-   มี Unused Access Analyzer
-   มี Findings สำหรับ Unused Roles / Credentials / Permissions ตามที่ตรวจพบ
-   มีรายการ Role ที่ต้องให้ Owner ยืนยัน
-   มีรายการ Permission ที่อาจลดได้

------------------------------------------------------------------------

## Lab 3: ตรวจสอบ Last Accessed Information และ Excessive IAM Permissions

### Objective

ตรวจสอบว่า User, Role และ Managed Policy สามารถเข้าถึง AWS Services ใด
และมีการเรียกใช้เมื่อใด เพื่อสนับสนุนการทำ Least Privilege

### Step 3.1 ตรวจสอบจาก AWS Console

1.  เปิด IAM
2.  เลือก Users, Roles หรือ Policies
3.  เลือก Entity ที่ต้องการตรวจ
4.  เปิดแท็บ **Last Accessed**
5.  ตรวจสอบ Service ที่มีการ Access
6.  ตรวจสอบ Last Accessed Date
7.  ตรวจสอบ Action-level information หาก AWS แสดงข้อมูล
8.  บันทึกผลและ Entity Owner

### Step 3.2 สร้าง Last Accessed Report ด้วย AWS CLI

ตัวอย่างตรวจสอบ Role:

``` bash
aws iam generate-service-last-accessed-details \
  --arn "arn:aws:iam::ACCOUNT_ID:role/ROLE_NAME" \
  --granularity SERVICE_LEVEL \
  --output json
```

คำสั่งจะคืน `JobId` ให้บันทึกไว้

``` bash
JOB_ID="JOB_ID_FROM_PREVIOUS_COMMAND"
```

ตรวจสอบสถานะ:

``` bash
aws iam get-service-last-accessed-details \
  --job-id "$JOB_ID" \
  --output json
```

เรียกซ้ำจน `JobStatus` เป็น `COMPLETED`

บันทึกผล:

``` bash
aws iam get-service-last-accessed-details \
  --job-id "$JOB_ID" \
  --output json \
  > evidence/native/role-last-accessed.json
```

หากต้องการดูรายละเอียดระดับ Action สำหรับ Service ที่รองรับ ให้ใช้
`--granularity ACTION_LEVEL` และตรวจสอบข้อจำกัดของ AWS ใน Service/Action
นั้น

### Step 3.3 ตรวจสอบ AWS Managed Policy ที่มีสิทธิ์กว้าง

ตรวจสอบ Policy ที่แนบกับ Role:

``` bash
aws iam list-attached-role-policies \
  --role-name ROLE_NAME
```

ตรวจสอบ Inline Policies:

``` bash
aws iam list-role-policies \
  --role-name ROLE_NAME
```

ตรวจสอบ Policy Version:

``` bash
aws iam get-policy \
  --policy-arn POLICY_ARN
```

``` bash
aws iam get-policy-version \
  --policy-arn POLICY_ARN \
  --version-id VERSION_ID
```

ตรวจสอบ Pattern เสี่ยงใน Policy JSON:

-   `"Action": "*"`
-   `"Resource": "*"`
-   `"iam:PassRole"` ที่กว้างเกินไป
-   `iam:AttachRolePolicy`, `iam:PutRolePolicy`,
    `iam:CreatePolicyVersion`
-   สิทธิ์แก้ Trust Policy
-   สิทธิ์แก้ Resource Policy
-   สิทธิ์อ่าน Secret หรือข้อมูลสำคัญโดยไม่จำกัด Resource
-   สิทธิ์แก้ Network, Logging หรือ Security Controls

การพบ Wildcard ไม่ได้แปลว่าเป็น Vulnerability เสมอไป ต้องตรวจสอบ Resource
Scope, Condition, Permission Boundary, SCP, Trust Policy และหน้าที่ของ Role
ประกอบกัน

### Step 3.4 ตรวจสอบ Policy ที่มีสิทธิ์ Administrator

ตัวอย่างค้นหา Role ที่แนบ AWS Managed Policy ชื่อ AdministratorAccess:

``` bash
aws iam list-roles --output json \
  | jq -r '.Roles[].RoleName' \
  | while read role; do
      aws iam list-attached-role-policies \
        --role-name "$role" \
        --output json \
        | jq -r --arg role "$role" \
          '.AttachedPolicies[]
           | select(.PolicyName == "AdministratorAccess")
           | [$role,.PolicyName,.PolicyArn] | @tsv'
    done
```

ค้นหา User ที่แนบ AdministratorAccess:

``` bash
aws iam list-users --query 'Users[].UserName' --output text \
  | tr '\t' '\n' \
  | while read user; do
      aws iam list-attached-user-policies \
        --user-name "$user" \
        --output json \
        | jq -r --arg user "$user" \
          '.AttachedPolicies[]
           | select(.PolicyName == "AdministratorAccess")
           | [$user,.PolicyName,.PolicyArn] | @tsv'
    done
```

คำสั่งนี้ตรวจเฉพาะ AWS Managed Policy ที่ชื่อดังกล่าว ไม่ครอบคลุม Customer Managed
Policy หรือ Inline Policy ที่ให้สิทธิ์เทียบเท่ากัน

### Step 3.5 ตรวจสอบ Permission Boundary และ Trust Policy

ตรวจสอบ Role:

``` bash
aws iam get-role \
  --role-name ROLE_NAME \
  --query 'Role.{Arn:Arn,Trust:AssumeRolePolicyDocument,Boundary:PermissionsBoundary,MaxSession:MaxSessionDuration}'
```

ตรวจสอบ User:

``` bash
aws iam get-user \
  --user-name USER_NAME
```

ตรวจสอบว่า:

-   Role เชื่อถือ Principal ใด
-   มี External ID หรือเงื่อนไขที่เหมาะสมหรือไม่
-   Trust Policy มี Principal กว้างเกินไปหรือไม่
-   มี Permission Boundary หรือไม่
-   มีการกำหนด Session Duration เหมาะสมหรือไม่

### Important Limitations

IAM Last Accessed Information:

-   แสดงข้อมูลการพยายามเรียก API ไม่ใช่เฉพาะคำสั่งที่สำเร็จ
-   ความครอบคลุมของ Action-level data แตกต่างกันตาม Service
-   มีช่วงเวลาการเก็บข้อมูลตามข้อกำหนดของ AWS (โดยทั่วไปสูงสุด 400 วัน
    หรือน้อยกว่านั้นในบาง Region)
-   ไม่ได้นำ Resource-based Policies, SCPs, Permissions Boundaries และทุก
    Policy Type มาคำนวณเป็น Effective Permission ในรายงาน Last Accessed
    แบบเดียวกัน
-   ใช้ CloudTrail เป็นหลักฐานประกอบเมื่อต้องตรวจสอบ API Event
    และผลสำเร็จ/ปฏิเสธ

เอกสาร AWS:
https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html

------------------------------------------------------------------------

## Lab 4: ตรวจสอบ AWS Config และ CloudTrail เพื่อยืนยันการใช้งาน

### Objective

ใช้ AWS Config ตรวจสอบสถานะ Credential และใช้ CloudTrail ค้นหากิจกรรมของ IAM
Principal เพื่อแยก Identity ที่ไม่ใช้งานจริงออกจาก Identity ที่ยังจำเป็น

### Step 4.1 ตรวจสอบ AWS Config

1.  เปิด AWS Config Console
2.  เลือก Rules
3.  ตรวจสอบว่ามี Recorder และ Rule ที่เกี่ยวข้อง
4.  ค้นหา Rule `iam-user-unused-credentials-check`
5.  ตรวจสอบ Parameter `maxCredentialUsageAge`
6.  หากยังไม่มี Rule ให้ประเมินก่อนเพิ่ม โดยตรวจสอบ Region Availability
    และค่าใช้จ่าย
7.  รอ Evaluation
8.  เปิด Noncompliant Resources
9.  ตรวจสอบ IAM User ที่ถูกแจ้งเตือน
10. ยืนยันผลกับ Credential Report และ Owner

Rule นี้ตรวจสอบ IAM User Password และ Active Access Keys
ที่ไม่ถูกใช้เกินจำนวนวันที่กำหนด ค่า Default ของ Rule คือ 90 วัน แต่ Region
Availability และ Resource Recording มีข้อจำกัด ต้องตรวจสอบ AWS Config
Documentation ก่อนใช้

### Step 4.2 ตรวจสอบ CloudTrail Event History

1.  เปิด CloudTrail Console
2.  เลือก Event history
3.  เลือกช่วงเวลาที่ต้องการตรวจ
4.  Filter Event name เช่น `AssumeRole`, `ConsoleLogin`,
    `CreateAccessKey`, `AttachRolePolicy`
5.  Filter Username หรือ Resource ตามที่ Console รองรับ
6.  เปิด Event Record
7.  ตรวจสอบ:
    -   EventTime
    -   EventSource
    -   EventName
    -   UserIdentity
    -   SourceIPAddress
    -   UserAgent
    -   ErrorCode / ErrorMessage
8.  บันทึก Event ที่เกี่ยวข้อง

### Step 4.3 ค้นหา IAM Events ด้วย AWS CLI

ตัวอย่างค้นหาเหตุการณ์เกี่ยวกับการเปลี่ยน IAM Policy ในช่วงเวลาที่กำหนด:

``` bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=iam.amazonaws.com \
  --max-results 50 \
  --output json \
  > evidence/native/cloudtrail-iam-events.json
```

ค้นหา EventName ที่สนใจด้วย jq:

``` bash
jq -r '
  .Events[]
  | [.EventTime,.EventName,.Username,.EventId]
  | @tsv
' evidence/native/cloudtrail-iam-events.json
```

ตัวอย่าง Event ที่ควรให้ความสำคัญ:

-   CreateAccessKey
-   DeleteAccessKey
-   UpdateAccessKey
-   AttachUserPolicy
-   AttachRolePolicy
-   PutUserPolicy
-   PutRolePolicy
-   UpdateAssumeRolePolicy
-   CreateLoginProfile
-   DeleteLoginProfile
-   CreatePolicyVersion
-   SetDefaultPolicyVersion

CloudTrail Event History โดยทั่วไปค้นหา Management Events ย้อนหลังได้ 90
วันในแต่ละ Region หากต้องการประวัติระยะยาวให้ตรวจ Trail และ Log Archive
ที่องค์กรตั้งค่าไว้

### Expected Result

-   มีรายการ IAM Users/Access Keys ที่ AWS Config แจ้ง Noncompliant
-   มีหลักฐาน CloudTrail ที่ช่วยยืนยันการใช้งานและการเปลี่ยนแปลงสิทธิ์
-   สามารถแยกข้อสงสัยออกจากข้อเท็จจริงได้

------------------------------------------------------------------------

# Part B -- Open-source Tools

## Lab 5: ติดตั้งและใช้งาน Prowler สำหรับ AWS Security Audit

### Objective

ใช้ Prowler ทำ Security Posture Assessment ของ AWS Account
และสร้างรายงานที่ใช้ประกอบการ Audit ได้

Prowler เป็น Open-source Cloud Security Tool ที่มี AWS Checks ครอบคลุมหลายด้าน
เช่น IAM, S3, EC2, Network, Logging และ Encryption

Repository: https://github.com/prowler-cloud/prowler

Documentation: https://docs.prowler.com/

### Step 5.1 สร้าง Python Virtual Environment

``` bash
python3 -m venv .venv-prowler
source .venv-prowler/bin/activate
python -m pip install --upgrade pip
```

Windows PowerShell:

``` powershell
py -m venv .venv-prowler
.\.venv-prowler\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

ติดตั้ง Prowler:

``` bash
pip install prowler
```

ตรวจสอบ:

``` bash
prowler --version
prowler aws --help
```

ควรตรวจสอบเวอร์ชันและ CLI Help ก่อนรัน เนื่องจาก Flag และ Output Format
อาจเปลี่ยนไปตาม Prowler Release

### Step 5.2 ตรวจสอบ AWS Profile

``` bash
aws sts get-caller-identity --profile audit
```

ตรวจสอบว่าใช้ Account ถูกต้อง จากนั้นรัน Prowler ด้วย Profile:

``` bash
prowler aws --profile audit
```

หรือ:

``` bash
prowler aws -p audit
```

### Step 5.3 เลือก Output Format และ Directory

ตัวอย่างสร้าง CSV และ JSON-OCSF:

``` bash
mkdir -p evidence/opensource/prowler

prowler aws \
  --profile audit \
  --output-formats csv json-ocsf \
  --output-directory evidence/opensource/prowler
```

บาง Release อาจใช้ Alias `-M` สำหรับ Output Formats ให้ตรวจ
`prowler aws --help`

**อย่าสมมติว่า HTML เป็น Output Format ของ CLI ทุก Version** Prowler รุ่นใหม่ใช้
CSV, JSON-ASFF และ JSON-OCSF เป็น Output หลักตามรุ่นที่ติดตั้ง และมี Dashboard
แยกต่างหาก

### Step 5.4 จำกัดการ Scan เฉพาะ IAM

``` bash
prowler aws \
  --profile audit \
  --services iam \
  --output-formats csv json-ocsf \
  --output-directory evidence/opensource/prowler/iam
```

หาก Flag `--services` หรือชื่อ Service เปลี่ยน ให้ตรวจ `prowler aws --help`
และเอกสาร Version ที่ติดตั้ง

### Step 5.5 ตรวจผลลัพธ์

ตรวจสอบไฟล์ที่สร้าง:

``` bash
find evidence/opensource/prowler -type f -maxdepth 3
```

เปิด CSV ด้วย Spreadsheet Tool หรือใช้ Python:

``` python
import csv
from pathlib import Path

for path in Path("evidence/opensource/prowler").rglob("*.csv"):
    print(f"\nREPORT: {path}")
    with path.open(newline="", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            status = row.get("STATUS") or row.get("status")
            if status and status.upper() == "FAIL":
                print(row)
```

ชื่อคอลัมน์อาจแตกต่างตาม Prowler Version และ Output Schema ให้ตรวจ Header
ของไฟล์จริง

### Step 5.6 วิเคราะห์ Findings

จัดกลุ่มผลตาม:

-   Severity
-   Service
-   Resource
-   Check ID
-   Compliance Framework
-   Remediation Guidance

เน้นตรวจ:

-   IAM Users without MFA
-   Root Account Security
-   Overly Permissive Policies
-   Access Analyzer Configuration
-   CloudTrail Configuration
-   S3 Public Access
-   Security Group Exposure
-   Encryption Configuration

Prowler เป็น Security Posture Scanner ไม่ใช่เครื่องมือยืนยันว่า IAM Permission
ใดถูกใช้จริงทั้งหมด ให้ใช้ IAM Access Analyzer และ Last Accessed Information
ประกอบ

### Step 5.7 เปรียบเทียบผลก่อนและหลังแก้ไข

1.  เก็บ Prowler Report รอบแรก
2.  เลือก Finding ที่ Owner อนุมัติให้แก้ไข
3.  ทำ Change Request
4.  ดำเนินการแก้ไขในเวลาที่อนุมัติ
5.  รัน Prowler ซ้ำด้วย Version และ Scope เดิม
6.  เปรียบเทียบ Finding Status
7.  เก็บหลักฐานก่อน/หลัง

------------------------------------------------------------------------

## Lab 6: ใช้ Cloudsplaining วิเคราะห์ IAM Excessive Permissions

### Objective

ตรวจสอบ IAM Policies ที่แนบกับ User/Role เพื่อหา Permission ที่อาจมีความเสี่ยง เช่น
Data Exfiltration, Resource Exposure, Infrastructure Modification และ
Privilege Escalation

Repository: https://github.com/salesforce/cloudsplaining

Documentation: https://cloudsplaining.readthedocs.io/

### Step 6.1 ติดตั้ง Cloudsplaining

สร้าง Virtual Environment แยก:

``` bash
python3 -m venv .venv-cloudsplaining
source .venv-cloudsplaining/bin/activate
python -m pip install --upgrade pip
pip install cloudsplaining
```

ตรวจสอบ:

``` bash
cloudsplaining --help
```

### Step 6.2 ตรวจสอบ AWS Identity

``` bash
aws sts get-caller-identity --profile audit
```

### Step 6.3 Download IAM Account Authorization Details

ใช้คำสั่ง:

``` bash
cloudsplaining download --profile audit
```

หากต้องการระบุชื่อไฟล์ Output ให้ตรวจสอบ Help ของ Version ที่ติดตั้ง:

``` bash
cloudsplaining download --help
```

ตัวอย่างกำหนด Output:

``` bash
cloudsplaining download \
  --profile audit \
  --output evidence/opensource/account-authorization-details.json
```

ไฟล์ Authorization Details ประกอบด้วยข้อมูล IAM Users, Groups, Roles และ
Policies ควรจัดเก็บเป็นข้อมูลอ่อนไหว จำกัดสิทธิ์ไฟล์และห้าม Upload ไปยัง Public
Repository

### Step 6.4 สร้าง Exclusions File

``` bash
cloudsplaining create-exclusions-file \
  --output-file evidence/opensource/exclusions.yml
```

เปิดไฟล์และกำหนด Exclusion
เฉพาะรายการที่มีเหตุผลทางธุรกิจและได้รับการยืนยันจากเจ้าของระบบ

อย่า Exclude Finding เพียงเพื่อทำให้ Report สะอาด

### Step 6.5 Scan IAM Authorization Details

``` bash
cloudsplaining scan \
  --input-file evidence/opensource/account-authorization-details.json \
  --exclusions-file evidence/opensource/exclusions.yml \
  --output evidence/opensource/cloudsplaining
```

ตรวจสอบ Help หาก CLI Version มีการเปลี่ยนชื่อ Parameter:

``` bash
cloudsplaining scan --help
```

### Step 6.6 วิเคราะห์ HTML Report

เปิด HTML Report ใน Browser ภายในเครื่อง ตรวจสอบประเภทความเสี่ยง:

1.  Data Exfiltration
2.  Infrastructure Modification
3.  Resource Exposure
4.  Privilege Escalation
5.  Credentials Exposure
6.  IAM Policies ที่ใช้ Wildcards
7.  Policies ที่ไม่ได้จำกัด Resource ARN

ตัวอย่าง Action ที่ควรตรวจสอบตามบริบท:

-   `s3:GetObject`
-   `secretsmanager:GetSecretValue`
-   `ssm:GetParameter`
-   `iam:PassRole`
-   `iam:AttachRolePolicy`
-   `iam:PutRolePolicy`
-   `iam:CreatePolicyVersion`
-   `sts:AssumeRole`

รายการนี้เป็นจุดเริ่มต้นสำหรับการ Review ไม่ใช่ข้อสรุปว่าทุก Action เป็นช่องโหว่

### Step 6.7 Triage Findings

สำหรับแต่ละ Finding:

1.  ระบุ Policy ARN
2.  ตรวจสอบว่า Policy เป็น AWS Managed หรือ Customer Managed
3.  ตรวจสอบว่าแนบกับ User, Group หรือ Role ใด
4.  ตรวจสอบว่า Role ถูก Assume โดยใคร
5.  ตรวจสอบ Workload ที่ใช้ Role
6.  ตรวจสอบ Resource Scope และ Condition
7.  ตรวจสอบ Last Accessed
8.  ขอ Owner ยืนยันการใช้งาน
9.  ระบุ Remediation ที่เหมาะสม

**ข้อจำกัด:** Cloudsplaining วิเคราะห์ Policy ที่อยู่ใน Account Authorization
Details และมีขอบเขตการวิเคราะห์ตามเครื่องมือ ไม่ใช่การคำนวณ Effective
Permissions ทุกชั้นแบบสมบูรณ์ ต้องตรวจ SCP, Resource Policy, Permission
Boundary, Session Policy และ Trust Policy เพิ่มเติม

------------------------------------------------------------------------

## Lab 7: ใช้ Parliament ตรวจสอบ IAM Policy

### Objective

ใช้ Parliament ตรวจสอบ Syntax, Action Names, Resource Format, Condition
และ Policy Patterns ที่อาจมีปัญหา

Repository: https://github.com/duo-labs/parliament

### Step 7.1 ติดตั้ง Parliament

``` bash
python3 -m venv .venv-parliament
source .venv-parliament/bin/activate
python -m pip install --upgrade pip
pip install parliament
```

ตรวจสอบ:

``` bash
parliament --help
```

### Step 7.2 Export IAM Policy สำหรับทดสอบ

สร้างไฟล์ตัวอย่าง `working/example-policy.json`:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BroadS3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "*"
    }
  ]
}
```

Policy นี้เป็นตัวอย่างสำหรับวิเคราะห์เท่านั้น ห้ามนำไปแนบกับ Production Identity

### Step 7.3 Run Parliament

``` bash
parliament --file working/example-policy.json
```

ตรวจสอบ Findings เช่น:

-   Resource ไม่ตรงกับรูปแบบที่ Action ต้องการ
-   Action/Service Prefix ไม่ถูกต้อง
-   Policy Structure ไม่ถูกต้อง
-   Policy Pattern ที่ควรตรวจสอบเพิ่มเติม

### Step 7.4 Export Policy จาก AWS Account

หากต้องการตรวจ Policy จริง ให้ใช้ Account Authorization Details:

``` bash
aws iam get-account-authorization-details \
  --output json \
  > evidence/opensource/account-authorization-details-for-parliament.json
```

ไฟล์นี้มีข้อมูล IAM ทั้ง Account จัดเก็บอย่างปลอดภัย

Parliament รองรับการอ่าน Authorization Details ตามรูปแบบที่ระบุใน Project:

``` bash
parliament \
  --auth-details-file evidence/opensource/account-authorization-details-for-parliament.json \
  --json
```

ตรวจสอบ Help ของ Version ที่ติดตั้งก่อนใช้งาน:

``` bash
parliament --help
```

### Step 7.5 วิเคราะห์ผล

ให้แยกผลออกเป็น:

-   Error: Policy มีปัญหาด้านโครงสร้างหรือความถูกต้อง
-   Warning: มี Pattern ที่ควรตรวจสอบ
-   Informational: ข้อมูลเพื่อประกอบการ Review

Parliament เป็น IAM Policy Linter ไม่ใช่ตัววัดว่า Permission ถูกใช้งานจริงหรือไม่
และไม่ควรใช้ผลจาก Linter เพียงตัวเดียวตัดสินว่าต้องลบ Policy

------------------------------------------------------------------------

# Part C -- รวมผลและจัดทำ Audit Report

## Lab 8: Correlate AWS Native และ Open-source Findings

### Objective

รวมผลจาก AWS Native Tools และ Open-source Tools เพื่อให้ได้ภาพรวมของ Unused
Identity, Excessive Permissions และ Security Misconfiguration

### Step 8.1 สร้าง Master Finding Register

ใช้ตาราง:

  ----------------------------------------------------------------------------------------------------------------
  Finding   Identity/Resource   Finding            Evidence Source  Severity   Owner    Recommendation    Status
  ID                                                                                                      
  --------- ------------------- ------------------ ---------------- ---------- -------- ----------------- --------
  IAM-001   user/example        Access Key         Credential       Medium     Team A   ยืนยัน Owner และ    Open
                                ไม่ได้ใช้งาน          Report                               Deactivate        
                                                                                        ตามอนุมัติ           

  IAM-002   role/example        Unused Role        Access Analyzer  Medium     Team B   ตรวจสอบ Workload  Open
                                                                                        ก่อนลบ             

  IAM-003   role/example        Excessive          Cloudsplaining   High       Team B   ลด                Open
                                Permissions                                             Action/Resource   

  IAM-004   policy/example      Wildcard Resource  Parliament       Medium     Team C   Review Resource   Open
                                                                                        Scope             

  SEC-001   Account             Security           Prowler          High       Cloud    Remediate         Open
                                Misconfiguration                               Team     ตามคำแนะนำ        
  ----------------------------------------------------------------------------------------------------------------

Severity ในตารางเป็นตัวอย่าง ต้องประเมินใหม่ตาม Business Impact, Exposure,
Exploitability และ Compensating Controls

### Step 8.2 จัดลำดับความสำคัญ

แนวทางตัวอย่าง:

**Critical / High**

-   Principal ที่ไม่ทราบเจ้าของและมีสิทธิ์ Administrator
-   Active Access Key ที่สงสัยว่ารั่วไหล
-   Role Trust Policy เปิดให้ External Principal โดยไม่มีเหตุผล
-   Permission ที่สามารถแก้ IAM Policies หรือ Assume Privileged Roles
    โดยไม่จำเป็น
-   Public Resource ที่เปิดเผยข้อมูลสำคัญ

**Medium**

-   Access Key ไม่ได้ใช้งานเกินนโยบาย
-   Role มีสิทธิ์มากกว่าหน้าที่
-   User ไม่มี MFA ตามนโยบาย
-   Policy มี Wildcard ที่ไม่จำเป็น

**Low / Informational**

-   Tag หรือ Owner Metadata ไม่ครบ
-   Role ที่ไม่พบกิจกรรมแต่มี Owner และ Business Justification
-   Policy ที่ Linter แจ้งเตือนแต่มีเหตุผลรองรับ

### Step 8.3 ยืนยันกับ Owner

ส่ง Finding ให้เจ้าของระบบตอบคำถาม:

1.  Identity นี้เป็นของบุคคลหรือ Workload ใด?
2.  ยังมี Application, Job หรือ Automation ใช้งานหรือไม่?
3.  มีการใช้งานตามรอบเดือน/ไตรมาส/ปีหรือไม่?
4.  Permission แต่ละชุดจำเป็นต่อการทำงานหรือไม่?
5.  สามารถจำกัด Resource ARN หรือ Condition ได้หรือไม่?
6.  มีระบบสำรองหรือ Disaster Recovery ที่ต้องใช้ Role นี้หรือไม่?
7.  ใครเป็นผู้อนุมัติการเปลี่ยนแปลง?

### Step 8.4 Remediation Plan

  -----------------------------------------------------------------------------
  Finding        Action         Pre-check      Validation     Rollback
  -------------- -------------- -------------- -------------- -----------------
  Unused Access  Deactivate Key ยืนยัน Owner และ ตรวจ           Reactivate ตาม
  Key                           Workload       Application /  Change Approval
                                               CloudTrail     

  Unused Role    Remove หลังยืนยัน ตรวจ Trust,    ทดสอบ Workload Restore
                                Attachments,                  Role/Policy จาก
                                Dependencies                  Backup

  Excessive      ลด Permission  วิเคราะห์ Last   ทดสอบ          Reattach Policy
  Policy                        Accessed และ   Application    Version เดิม
                                CloudTrail                    

  Wildcard       จำกัด ARN       ตรวจ Resource  Policy         Restore Previous
  Resource                      Pattern        Simulator /    Version
                                               Integration    
                                               Test           

  Unknown User   Disable        ยืนยันตัวตนและ    ตรวจ Access    Re-enable ตาม
                 หลังอนุมัติ        Owner          Logs           Incident/Change
                                                              Process
  -----------------------------------------------------------------------------

**ห้ามทำ Automated Remediation กับ Production โดยไม่ผ่าน Approval, Testing
และ Rollback Plan**

------------------------------------------------------------------------

# Part D -- Optional: สร้าง Audit Script แบบ Read-only

## Lab 9: เก็บ IAM Inventory อัตโนมัติด้วย AWS CLI และ Python

### Objective

สร้างชุดคำสั่งรวบรวมข้อมูล IAM ที่ใช้ทำ Audit ซ้ำได้

### Step 9.1 สร้าง Bash Script

สร้าง `working/collect-iam-inventory.sh`:

``` bash
#!/usr/bin/env bash
set -euo pipefail

OUT="${1:-evidence/native/inventory}"
mkdir -p "$OUT"

echo "[+] Checking AWS identity"
aws sts get-caller-identity > "$OUT/caller-identity.json"

echo "[+] Exporting IAM users"
aws iam list-users > "$OUT/users.json"

echo "[+] Exporting IAM roles"
aws iam list-roles > "$OUT/roles.json"

echo "[+] Exporting IAM policies"
aws iam list-policies \
  --scope Local \
  --only-attached \
  > "$OUT/customer-managed-attached-policies.json"

echo "[+] Exporting account authorization details"
aws iam get-account-authorization-details \
  > "$OUT/account-authorization-details.json"

echo "[+] Generating credential report"
aws iam generate-credential-report

echo "[+] Downloading credential report"
aws iam get-credential-report \
  --query Content \
  --output text \
  | base64 --decode \
  > "$OUT/credential-report.csv"

echo "[+] Completed. Files saved in $OUT"
```

สำหรับ macOS ให้เปลี่ยน `base64 --decode` เป็น `base64 -D` หากจำเป็น

กำหนด Execute Permission:

``` bash
chmod 700 working/collect-iam-inventory.sh
```

Run:

``` bash
./working/collect-iam-inventory.sh
```

Script นี้เป็นการรวบรวมข้อมูลเท่านั้น ไม่แก้ไข IAM Resources

### Step 9.2 ตรวจสอบ Policy ที่มี Wildcard

ตัวอย่าง Python เพื่อค้นหา Statement ที่มี `Action: "*"` หรือ `Resource: "*"` ใน
Authorization Details:

``` python
import json
from pathlib import Path

source = Path(
    "evidence/native/inventory/account-authorization-details.json"
)

data = json.loads(source.read_text(encoding="utf-8"))

def values(value):
    if isinstance(value, list):
        return value
    return [value]

def inspect_policy(owner, policy_name, document):
    for statement in values(document.get("Statement", [])):
        if not isinstance(statement, dict):
            continue

        actions = values(statement.get("Action", []))
        resources = values(statement.get("Resource", []))

        if "*" in actions or "*" in resources:
            print({
                "owner": owner,
                "policy": policy_name,
                "effect": statement.get("Effect"),
                "actions_wildcard": "*" in actions,
                "resources_wildcard": "*" in resources,
                "sid": statement.get("Sid"),
            })

for user in data.get("UserDetailList", []):
    for policy in user.get("UserPolicyList", []):
        inspect_policy(user["UserName"], policy.get("PolicyName"), policy["PolicyDocument"])

for role in data.get("RoleDetailList", []):
    for policy in role.get("RolePolicyList", []):
        inspect_policy(role["RoleName"], policy.get("PolicyName"), policy["PolicyDocument"])

for group in data.get("GroupDetailList", []):
    for policy in group.get("GroupPolicyList", []):
        inspect_policy(group["GroupName"], policy.get("PolicyName"), policy["PolicyDocument"])
```

**ข้อจำกัด:** Script นี้เป็น Heuristic เบื้องต้น ไม่ได้คำนวณ Effective Permissions
และอาจไม่ครอบคลุม Policy ทุกชนิด เช่น AWS Managed Policies ที่แนบอยู่, SCP,
Resource Policies, Permission Boundaries และ Session Policies

------------------------------------------------------------------------

# 5. Audit Report Template

สร้างไฟล์ `reports/aws-account-audit-report.md`:

``` markdown
# AWS Account Security Audit Report

## 1. Audit Information

- AWS Account ID:
- Account Name:
- Audit Date:
- Auditor:
- AWS Region(s):
- Audit Scope:
- Tools and Versions:

## 2. Executive Summary

- Total IAM Users:
- Total IAM Roles:
- Active Access Keys:
- Unused Credentials:
- Unused Roles:
- Excessive Permission Findings:
- High/Critical Security Findings:

## 3. Scope and Methodology

- AWS Native Tools:
- Open-source Tools:
- Tracking Period:
- Evidence Sources:
- Limitations:

## 4. Key Findings

| ID | Finding | Severity | Affected Entity | Recommendation | Owner | Status |
|---|---|---|---|---|---|---|

## 5. IAM Identity Review

- Users without MFA:
- Unused Users:
- Unused Access Keys:
- Roles without recent activity:
- Unknown Owners:
- Privileged Identities:

## 6. IAM Permission Review

- AdministratorAccess Attachments:
- Wildcard Actions:
- Wildcard Resources:
- Privilege Escalation Risks:
- Data Exfiltration Risks:
- Trust Policy Risks:

## 7. Tool Results

- IAM Credential Report:
- IAM Access Analyzer:
- AWS Config:
- CloudTrail:
- Prowler:
- Cloudsplaining:
- Parliament:

## 8. Remediation Plan

| Finding ID | Action | Owner | Due Date | Approval | Validation |
|---|---|---|---|---|---|

## 9. Exceptions

- Identity:
- Business Justification:
- Risk Accepted By:
- Expiry Date:

## 10. Conclusion

## 11. Evidence Index
```

------------------------------------------------------------------------

# 6. Final Checklist

## AWS Native Audit

-   [ ] ยืนยัน Account ID และ Auditor Identity
-   [ ] Export IAM Users
-   [ ] Export IAM Roles
-   [ ] สร้าง Credential Report
-   [ ] ตรวจ Access Key Last Used
-   [ ] เปิด/ตรวจ IAM Access Analyzer Unused Access
-   [ ] ตรวจ Last Accessed Information
-   [ ] ตรวจ AdministratorAccess และ Wildcard Policies
-   [ ] ตรวจ Trust Policy และ Permission Boundary
-   [ ] ตรวจ AWS Config
-   [ ] ตรวจ CloudTrail

## Open-source Audit

-   [ ] ติดตั้ง Prowler
-   [ ] รัน Prowler AWS Scan
-   [ ] Export CSV / JSON-OCSF
-   [ ] ติดตั้ง Cloudsplaining
-   [ ] Download Account Authorization Details
-   [ ] Scan IAM Policies ด้วย Cloudsplaining
-   [ ] ติดตั้ง Parliament
-   [ ] Lint IAM Policies ด้วย Parliament
-   [ ] เก็บ Version ของ Tools และ Scan Date

## Reporting and Remediation

-   [ ] รวม Findings ใน Master Register
-   [ ] จัดระดับความเสี่ยง
-   [ ] ยืนยัน Owner ของ Identity
-   [ ] ยืนยัน Business Usage
-   [ ] จัดทำ Remediation Plan
-   [ ] ขออนุมัติก่อนเปลี่ยนแปลง
-   [ ] ทดสอบและทำ Rollback Plan
-   [ ] Re-scan หลังแก้ไข
-   [ ] จัดเก็บ Evidence อย่างปลอดภัย

------------------------------------------------------------------------

# 7. Expected Deliverables

``` text
aws-account-audit/
├── evidence/
│   ├── native/
│   │   ├── caller-identity.json
│   │   ├── iam-users.json
│   │   ├── iam-roles.json
│   │   ├── credential-report.csv
│   │   ├── unused-access-findings.json
│   │   └── cloudtrail-iam-events.json
│   └── opensource/
│       ├── prowler/
│       ├── account-authorization-details.json
│       ├── cloudsplaining/
│       └── parliament/
├── reports/
│   └── aws-account-audit-report.md
└── working/
    ├── collect-iam-inventory.sh
    └── example-policy.json
```

------------------------------------------------------------------------

# 8. Official Documentation and Tool References

## AWS Native

-   IAM Credential Reports:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html
-   Find Unused Credentials:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_finding-unused.html
-   IAM Access Analyzer -- Unused Access:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-create-unused.html
-   IAM Access Analyzer Findings:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html
-   IAM Last Accessed:
    https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html
-   AWS Config Unused Credentials Rule:
    https://docs.aws.amazon.com/config/latest/developerguide/iam-user-unused-credentials-check.html
-   CloudTrail Event History:
    https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
-   AWS CLI IAM Reference:
    https://docs.aws.amazon.com/cli/latest/reference/iam/

## Open-source

-   Prowler: https://github.com/prowler-cloud/prowler
-   Prowler AWS Getting Started:
    https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/providers/aws/getting-started-aws.mdx
-   Cloudsplaining: https://github.com/salesforce/cloudsplaining
-   Cloudsplaining Documentation: https://cloudsplaining.readthedocs.io/
-   Parliament: https://github.com/duo-labs/parliament

------------------------------------------------------------------------

## Lab Completion Criteria

ผู้เรียนถือว่าผ่าน Lab เมื่อสามารถ:

1.  รวบรวม IAM Inventory และ Credential Status ได้
2.  ระบุ Credentials และ Roles ที่ควรตรวจสอบเรื่องการไม่ใช้งานได้
3.  วิเคราะห์ Unused Permissions ด้วย IAM Access Analyzer ได้
4.  ตรวจสอบ Last Accessed และ Policy Attachments ได้
5.  รัน Prowler และอ่าน Security Findings ได้
6.  รัน Cloudsplaining และ Parliament กับ IAM Policies ได้
7.  แยก Finding ที่เป็นความเสี่ยงจริงออกจาก False Positive โดยยืนยันกับ Owner
8.  จัดทำ Audit Report และ Remediation Plan ได้โดยไม่เปลี่ยนแปลง Production
    ก่อนรับอนุมัติ

**จบ Lab: AWS Account Audit -- Unused Resources and Excessive
Permissions**
