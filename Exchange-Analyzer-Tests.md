This document contains the tests performed by the Exchange Analyzer.

### Exchange Servers

| Name | Description | Reference |
|:---:|:---:|:---:|
| Exchange Versions | Exchange Analyzer supports Exchange Server 2013 or later. | [[More Info|EXSRV001]] |
| Build Numbers | Check if Exchange Servers are running the latest build. | [[More Info|EXSRV002]]|

### Client Access

| Name | Description | Reference |
|:---:|:---:|:---:|
| Client Access Namespaces | Check if multiple namespaces exist for a protocol within the same AD site. | [[More Info|CAS001]] |
| Server FQDNs in URLs | Check that CAS URLs don't contain server FQDNs. |
| SSL 3.0 Protocol | Check that SSL 3.0 is disabled. | [[More Info|CAS003]] |
| Client Access TTLs | Check that TTLs on DNS entries for CAS namespaces are not excessive | [[More Info|CAS005]]


### POP

| Name | Description | Reference |
|:---:|:---:|:---:|
| POP Service Status | Reports the status of POP services. | [[More Info|POP001]] |
| POP Secure Login | Checks that insecure POP logins are not permitted. | [[More Info|POP002]] |
| POP Protocol Logging | Checks that protocol logging is not enabled for POP. | [[More Info|POP003]] |

### Databases

| Name | Description | Reference |
|:---:|:---:|:---:|
| Database Backups | Check that a database backup has run in the last 24 hours | [[More Info|DB001]] |

### Active Directory

| Name | Description | Reference |
|:---:|:---:|:---:|
| AD Domain Level | Check that the Active Directory Domain(s) are Windows 2008 or greater| [[More Info|AD001]] |
| AD Forest Level | Check that the Active Directory Forest is Windows 2008 or greater | [[More Info|AD002]] |


### Hardware

| Name | Description | Reference |
|:---:|:---:|:---:|
| Physical or Virtual | Checks whether Exchange servers are physical or virtual. | [[More Info|HW001]] |
