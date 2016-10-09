Classic Load Balancer

## Step 1: Define Load Balancer
#### Basic Configuration
Load Balancer name: | PHP-LB
:--- | :---
Create LB Inside: | My Default VPC `Default`
Create an internal load balancer: | ☑️ `Default`

Listener Configuration: 

Load Balancer Protocol | Load Balancer Port
:--- | :---
HTTP | 80 `Default`
HTTPS | 443

#### Availability Zones
VPC: vpc-dasd12 `Default`

Selecte all subnets

## Step 2: Assign Security Groups

**Assign a security group:** Select an existing security group

Security Group ID | Name | Description
--- | --- | ---
sg-XXXXXXXX | default | AWS-OpsWorks-LB-Server | AWS OpsWorks load balancer - do not change or delete

## Step 3: Configure Security Settings
`Improve your load balancer's security. Your load balancer is not using any secure listener.`

## Step 4: Configure Health Check
Ping Protocol | TCP		
-:--- | :---		
-Ping Port | 80		

## Step 5: Add EC2 Instances
`Default`

## Step 6: Add Tags
`Default`

## Step 7. Review and Create
```
http://php-lb-XXXXXXXXXX.us-east-1.elb.amazonaws.com
```

---

## Custom Domain Configuration
[[Custom Domain]]