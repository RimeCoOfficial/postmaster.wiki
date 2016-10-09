Application Load Balancer

## Step 1: Configure Load Balancer
#### Basic Configuration
Name: | PHP-LB
:--- | :---
Scheme: | internet-facing `Default`

#### Listeners
Load Balancer Protocol | Load Balancer Port
:--- | :---
HTTP | 80 `Default`
HTTPS | 443

#### Availability Zones
VPC: vpc-dasd12 `Default`

Selecte all subnets

## Step 2: Configure Security Settings
`!!!`

## Step 3: Configure Security Groups

**Assign a security group:** Select an existing security group

Security Group ID | Name | Description
--- | --- | ---
sg-XXXXXXXX | default | AWS-OpsWorks-LB-Server | AWS OpsWorks load balancer - do not change or delete

## Step 4: Configure Routing

##5. Register Targets

## 6. Review

---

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

## Custom Domain Configuration
[[Custom Domain]]