## Domains `mail.example.com`
 
1. Generate DKIM
- Verify This Domain
- Use Route 53

##### Route 53 - Records
Name | Type | Value
---- | ---- | -----
mail.example.com | MX | 10 inbound-smtp.us-west-2.amazonaws.com
_amazonses.mail.example.com. | TXT | "11c8347375c790+60e154ce4a58e5117fWDOtZt+dM0="
a29aefa73026274b8295396b37c45447._domainkey.mail.example.com. | CNAME | a29aefa73026274b8295396b37c45447.dkim.amazonses.com
bd4d421819d0ecbd730bb29a7eea25c0._domainkey.mail.example.com. | CNAME | bd4d421819d0ecbd730bb29a7eea25c0.dkim.amazonses.com
c69af968a9a59428b3dc1b67bdee1a1a._domainkey.mail.example.com. | CNAME | c69af968a9a59428b3dc1b67bdee1a1a.dkim.amazonses.com

**GoDaddy settings for incoming mails**

Name | Type | Value
---- | ---- | -----
mail.example.com. | MX | 0	smtp.secureserver.net. <br> 10	mailstore1.secureserver.net.

## Emails `postmaster@mail.example.com`

### Notifications
