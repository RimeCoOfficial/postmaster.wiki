## Domains `mail.example.com`
 
1. Generate DKIM
- Verify This Domain
- Use Route 53

##### Route 53 - Records
Name | Type | Value
---- | ---- | -----
mail.example.com | MX | 10 inbound-smtp.us-east-1.amazonaws.com
_amazonses.mail.example.com. | TXT | "XXXXX"
XXXXX._domainkey.mail.example.com. | CNAME | XXXXX.dkim.amazonses.com
XXXXX._domainkey.mail.example.com. | CNAME | XXXXX.dkim.amazonses.com
XXXXX._domainkey.mail.example.com. | CNAME | XXXXX.dkim.amazonses.com

**GoDaddy settings for incoming mails**

Name | Type | Value
---- | ---- | -----
mail.example.com. | MX | 0  smtp.secureserver.net. <br> 10  mailstore1.secureserver.net.

#### Notifications
- bounces, complaints, deliveries - [SNS Topics](../SNS,-SQS)
- Email feedback - Disable

#### DKIM
Enable

## Emails `postmaster@mail.example.com`

#### Notifications
- bounces, complaints, deliveries - [SNS Topics](../SNS,-SQS)
- Email feedback - Disable

#### DKIM
Enable

## Domain SPF
Name | Type | Value
---- | ---- | -----
mail.example.com. | TXT | "<Value>v=spf1 a mx include:amazonses.com ~all</Value>"
