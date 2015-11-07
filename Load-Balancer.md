## Step 1: Configuration

Load Balancer name: | PHP-LB
:--- | :---
Create LB Inside: | My Default VPC `Default`

## Step 2: Security Groups
Name | Description
:--- | :---
default | default VPC security group

## Step 3: Security Settings
`Default`

## Step 4: Health Check
Ping Protocol | TCP
:--- | :---
Ping Port | 80

# Route 53
Name: | mail.rime.co.  
:--- | :---
Type: | A  - IPv4 address
Alias: |Yes
Alias Target: | -- *Elastic Load Balancers* -- PHP-LB

Name | Type | Value
---- | ---- | -----
mail.example.com | A | ALIAS dualstack.php-lb-XXXXXXXXXX.us-west-2.elb.amazonaws.com.