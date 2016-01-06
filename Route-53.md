## Hosted Zone `postmaster`
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
postmaster.example.com. | Public | 3 | |

### Records
- 2 Default (NS, SOA)
- 1 [[Load-Balancer#route-53]] (A)

## Hosted Zone `mail`
Domain Name | Type | Record Set Count | Comment | Hosted Zone ID
----------- | ---- | ---------------- | ------- | --------------
mail.example.com. | Public | 6 | |

### Records
- 5 [[SES#route-53 - records]] (MX, TXT, 3 CNAME)
- 1 [[SES#domain spf]] (TXT)