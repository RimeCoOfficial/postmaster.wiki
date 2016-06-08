Replace `example.com` with `postmaster.example.com` for subdomain configuration

## Hosted Zone `postmaster`
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
example.com. | Public | 8 | |

## Record Set
### `NS` Nameserver (Default)
Name | Type | Value
---- | ---- | -----
example.com. | NS | ns-1111.awsdns-11.co.uk. <br> ns-2222.awsdns-22.org. <br> ns-333.awsdns-33.com. <br> ns-444.awsdns-44.net. `Default`

### `SOA` Start Of Authority (Default)
Name | Type | Value
---- | ---- | -----
example.com. | SOA | ns-1111.awsdns-11.co.uk. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400 `Default`

### `A` Alias
Name: | postmaster.example.com.  
:--- | :---
Type: | A  - IPv4 address
Alias: |Yes
Alias Target: | -- *Elastic Load Balancers* -- PHP-LB [[LB|Load Balancer]]

Name | Type | Value
---- | ---- | -----
example.com. | A | dualstack.php-lb-XXXXXXXXXX.us-east-1.elb.amazonaws.com.