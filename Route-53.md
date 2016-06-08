## `CNAME` Subdomain
Name | Type | Value
---- | ---- | -----
dkim_xxxxx-11111._domainkey.example.com. | CNAME | example.com [[SES|SES#Route-53 - records]]
dkim_xxxxx-22222._domainkey.example.com. | CNAME | example.com [[SES|SES#Route-53 - records]]
dkim_xxxxx-33333._domainkey.example.com. | CNAME | example.com [[SES|SES#Route-53 - records]]

## `TXT`
Name | Type | Value
---- | ---- | -----
_amazonses.example.com | TXT | "ses_key-XXXXXXX" [[SES|SES#Route-53 - records]]
example.com. | TXT | "v=spf1 a mx include:amazonses.com ~all" [[SPF|SES#domain spf]]

## `postmaster.example.com`
*[[Custom Subdomain|Custom Domain]] config*