## Domains

### Verify a New Domain
**Domain:** example.com  

- [x] Generate DKIM Settings

#### Route 53 - Records
Name | Type | Value
---- | ---- | -----
example.com | MX | 10 inbound-smtp.us-east-1.amazonaws.com
_amazonses.example.com. | TXT | "XXXXX"
XXXXX._domainkey.example.com. | CNAME | XXXXX.dkim.amazonses.com
XXXXX._domainkey.example.com. | CNAME | XXXXX.dkim.amazonses.com
XXXXX._domainkey.example.com. | CNAME | XXXXX.dkim.amazonses.com

#### GoDaddy settings for incoming mails

Name | Type | Value
---- | ---- | -----
example.com. | MX | 0  smtp.secureserver.net. <br> 10  mailstore1.secureserver.net.

## Email Addresses
## Verify a new Email Address
**Email Address:** postmaster@example.com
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
