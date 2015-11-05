## Settings
**Name** | Postmaster
| :--- | :--- |
**Region** | US West (Oregon)
**Default operating system** | Ubuntu 14.04 LTS
**Default root device type** | EBS backed
**Default SSH key** | No default key
**Hostname theme** | Baked Goods

## Configuration management
**Chef version** | 11.10
| :--- | :--- |
**Use custom Chef cookbooks** | yes
Repository type | Git
Repository URL | https://github.com/RimeOfficial/opsworks-cookbooks
Repository SSH key | –
Branch/Revision | master
**Manage Berkshelf** | no

#### Custom Json
https://github.com/RimeOfficial/postmaster/blob/master/opsworks/custom.json

> #### IAM
> **User:** `OpsWorks.postmaster`  
> **Permissions:** `AmazonS3FullAccess`, `AmazonSESFullAccess`, `AmazonSQSFullAccess`
>
> Replace `aws_account_id`, `aws_access_key`, `aws_secret_key`
> https://github.com/RimeOfficial/postmaster/blob/master/opsworks/custom.json#L7-L9
> [blob/master/opsworks/custom.json#L7-L9](../../blob/master/opsworks/custom.json#L7-L9)

## Security

**Use OpsWorks security groups** | yes
| :--- | :--- |