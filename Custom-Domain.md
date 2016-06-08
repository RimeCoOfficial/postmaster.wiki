## Hosted Zone `postmaster`
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
postmaster.example.com. | Public | 8 | |

# Record Set

## `A` Alias
Name | Type | Value
---- | ---- | -----
postmaster.example.com. | A | dualstack.php-lb-XXXXXXXXXX.us-east-1.elb.amazonaws.com. [[LB|Load Balancer#Route 53]]


## `NS` Nameserver
Name | Type | Value
---- | ---- | -----
postmaster.example.com. | NS | ns-1111.awsdns-11.co.uk. <br> ns-2222.awsdns-22.org. <br> ns-333.awsdns-33.com. <br> ns-444.awsdns-44.net. `Default`

## `SOA` Default
Name | Type | Value
---- | ---- | -----
postmaster.example.com. | SOA | ns-1111.awsdns-11.co.uk. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400 `Default`