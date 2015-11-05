## Parameter Group
Parameter Group Family | mysql5.6  
:--- | :---
Name | basic-pg
Description | basic pg

### Parameters Comparison
Parameter | basic-pg | default.mysql5.6
:--- | :--- | :---
slow_query_log | 1 | &lt;engine-default&gt;
innodb_autoinc_lock_mode | 0 | &lt;engine-default&gt;

---

## Security Group
Security group name | rds
:--- | :---
Description | rds
VPC | `Default`

### Inbound 
Type | Protocol | Port Range | Source
---- | -------- | ---------- | ------
MYSQL/Aurora | TCP | 3306 | sg-abcdefgh (AWS-OpsWorks-PHP-App-Server)

### Outbound 
Type | Protocol | Port Range | Source
---- | -------- | ---------- | ------
All traffic | All | 0-65535 | Anywhere 0.0.0.0/0

---

## Instance
### DB Details
#### Instance Specifications
DB Engine | mysql
:--- | :---
License Model | General Public License
DB Engine Version | 5.6.23
DB Instance Class | db.t2.micro
Multi-AZ Deployment | No
Storage Type | General Purpose (SSD) `Default`
Allocated Storage* | 10 GB

#### Settings
DB Instance Identifier* | mydbinstance
:--- | :---
Master Username* | awsuser
Master Password* | mypassword

### Advanced Settings
#### Network & Security
VPC* | Default VPC `Default`
:--- | :---
Subnet Group | default `Default`
Publicly Accessible | No
Availability Zone | No Preference `Default`
VPC Security Group(s) | Create new Security Group `Default` <br> AWS-OpsWorks-DB-Master-Server

#### Database Options
Database Name | ci_postmaster
:--- | :---
Database Port | 3306 `Default`
DB Parameter Group | basic-pg
Option Group | default.mysql5.6 `Default`

#### Backup
`Default`

#### Maintenance
`Default`