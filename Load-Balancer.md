## Step 1: Configuration

Load Balancer name: | PHP-LB
:--- | :---
Create LB Inside: | My Default VPC `Default`

## Step 2: Security Groups
**Assign a security group:** Select an existing security group

Security Group ID | Name | Description
--- | --- | ---
sg-XXXXXXXX | default | AWS-OpsWorks-LB-Server | AWS OpsWorks load balancer - do not change or delete

## Step 3: Security Settings
`Default`

## Step 4: Health Check
Ping Protocol | TCP
:--- | :---
Ping Port | 80

## URL
```
http://php-lb-XXXXXXXXXX.us-east-1.elb.amazonaws.com
```

## For custom domain `example.com` or subdomain `postmaster.example.com`
[[Custom Domain]] config