## Government
Governments are entities that match donations, administer donation programs and possibly run elections. All records are located against the government entity 
```
required fields:
id*
slug - varchar(24) - the subdomain and huma-nreadable name for the government (i.e. portland, seattle). must be alphanumeric. will be used for folders & naming items in the system

not required
name - varchar(255) - the display name of the government program
website - varchar(255) - the government's main website for the matching program
domain - varchar(255) - the fully qualified domain name for the program (https://www.portlandopenelections.org)

```
## User
```
id*
email - varchar(255) - required - the email of the user
phone - uinteger(64) - the phone number of the user
salt - varchar(255) - required - the application generated salt for the password
passwordHash - varchar(255) - required - the salted md5 hash of the password (salt + password)
```
## Permissions

## Campaign
## Election Season
## Donor
## Donor Match
## Resident Record
## 


*UID - secure unique identifier - created in postgres