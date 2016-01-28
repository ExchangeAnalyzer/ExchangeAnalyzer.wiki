This document contains the tests performed by the Exchange Analyzer, with their corresponding Test ID and Reference. The Reference should support the test, either by backing up the claim (i.e. "Mailbox servers should have at least 8GB RAM") and/or providing more detail to the user who is running the Exchange Analyzer.

### Exchange Servers

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| EXSRV001 | Exchange Versions | Exchange Analyzer supports Exchange Server 2013 or later. | [[More Info|EXSRV001]] | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |
| EXSRV002 | Build Numbers | Check if Exchange Servers are running the latest build. | [[More Info|EXSRV002]]| Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

### Client Access

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| CAS001 | Client Access Namespaces | Check if multiple namespaces exist for a protocol within the same AD site. | [[More Info|CAS001]] | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |
| CAS002 | Server FQDNs in URLs | Check that CAS URLs don't contain server FQDNs. | [[More Info|CAS002]] | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

###Databases

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| DB001 | Database Backups | Check that a database backup has run in the last 24 hours | [[More Info|DB001]] | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

###Active Directory

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| AD001 | AD Domain Level | Check that the Active Directory Domain(s) are Windows 2008 or greater| [[More Info|AD001]] | Implemented | [Damian Scoles](http://justaucguy.wordpress.com/) |
| AD002 | AD Forest Level | Check that the Active Directory Forest is Windows 2008 or greater | [[More Info|AD001]] | Implemented | [Damian Scoles](http://justaucguy.wordpress.com/) |