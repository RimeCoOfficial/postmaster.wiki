## Settings
Name | postmaster
:--- | :---
Type | PHP
Document root |

## Data Sources
Data source type | RDS
:--- | :---
Database instance | mydbinstance `Default`
Database name | ci_postmaster

## Application Source
Repository type | Git
:--- | :---
Repository URL | https://github.com/RimeOfficial/postmaster
Repository SSH key | 
Branch/Revision | master

## Environment Variables
`-`

## Add Domains
`-`

## SSL Settings
Enable SSL | No
:--- | :---

## Custom Chef Recipes
Repository URL | `https://github.com/RimeOfficial/opsworks-cookbooks`
:--- | :---
**Setup**            | 
**Configure**        | 
**Deploy**           | `composer::install`, `phpenv::php_env_vars`
**Undeploy**         | 
**Shutdown**         | 