## Hosted Zone `postmaster`
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
postmaster.example.com. | Public | 3 | |

# Record Set

## `A` Alias
Name | Type | Value
---- | ---- | -----
postmaster.example.com. | A | dualstack.php-lb-XXXXXXXXXX.us-east-1.elb.amazonaws.com. [#]([[Load-Balancer#route-53]])

### Records
- 2 Default (NS, SOA)
- 1 [[Load-Balancer#route-53]] (A)

### Others Records
- 4 [[SES#route-53 - records]] (TXT, 3 CNAME)
- 1 [[SES#domain spf]] (TXT)