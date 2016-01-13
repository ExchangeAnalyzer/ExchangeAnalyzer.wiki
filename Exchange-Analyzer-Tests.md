This document contains the tests performed by the Exchange Analyzer, with their corresponding Test ID and Reference. The Reference should support the test, either by backing up the claim (i.e. "Mailbox servers should have at least 8GB RAM") and/or providing more detail to the user who is running the Exchange Analyzer.

### Exchange Servers

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| EXSRV001 | Exchange Versions | Exchange Analyzer supports Exchange Server 2013 or later. | [Wiki](https://github.com/cunninghamp/ExchangeAnalyzer/wiki/Frequently-Asked-Questions#why-doesnt-exchange-analyzer-support-exchange-server-2010-or-earlier) | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |
| EXSRV002 | Build Numbers | Check if Exchange Servers are running the latest build. | [Exchange Server Pro](http://exchangeserverpro.com/exchange-best-practices-keeping-servers-updates/) | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

### Client Access

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| CAS001 | Client Access Namespaces | Check if multiple namespaces exist for a protocol within the same AD site. | [Exchange Server Pro](http://exchangeserverpro.com/exchange-best-practices-client-access-namespaces/) | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |
| CAS002 | Server FQDNs in URLs | Check that CAS URLs don't contain server FQDNs. | [TechNet](https://technet.microsoft.com/en-us/library/dd351044(v=exchg.150).aspx#digitalcertificatesbestpractices) | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

###Databases

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| DB001 | Database Backups | Check that a database backup has run in the last 24 hours | n/a | Implemented | [Paul Cunningham](http://exchangeserverpro.com) |

###Active Directory

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| AD001 | AD Domain Level | Check that the Active Directory Domain(s) are Windows 2008 or greater| n/a | In Progress | [Damian Scoles](http://justaucguy.wordpress.com/) |
| AD002 | AD Forest Level | Check that the Active Directory Forest is Windows 2008 or greater | n/a | In Progress | [Damian Scoles](http://justaucguy.wordpress.com/) |