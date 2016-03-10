##Proposed Tests

This document contains a draft list of proposed tests to be performed by the Exchange Analyzer. Any tests prefixed with a Test ID in bold have already been added to the Exchange Analyzer.

Active Directory

- Active Directory server down or unreachable
- Active Directory server has less than 4 GB of memory
- FSMO Role availability
- Directory Server DNS name resolution failure
- Empty server container in legacy admin group
- The Microsoft System Attendant attribute is missing
- Permissions inheritance block on configuration object
- Permissions Inheritance Block on Domain Object
- The Write DACL for the Exchange Enterprise Servers group should be removed from the root of the domain
- A Single-labeled DNS Domain was Detected
- Domain controllers are not running latest service pack
- Some dcs arent gcs
- **AD001 and AD002** 2008+ FFL? (2003 not supported)

Exchange Organization

- Split-permission not used


Windows Server (Per Server)

- **WSSRV001:** Free space on C: volume - alert if less than 30% or less than 30Gb
- **WSSRV002:** Total size of C: volume at least 130GB
- Depth of IIS logs (age of oldest log) - if exceeds 90 days (which indicates no compression or clean-up is occurring)
- Exchange server running SQL Server (or, a SQL product is installed)
- **WSSRV003:** Pagefile RAM + 10MB
- Uac disabled
- Nlb installed
- Windows OSes aren’t at latest service pack
- No windows updates in x days
- Check for os prerequsites (not sure how they’d be missing)
- Check for non-os prerequsites
- Server doesn’t have static ip
- Non-microsoft software installed (firefox, whatever)
- This Exchange server is also a domain controller, which is not a recommended configuration
- Too many local admins
- IIS SMTP Service Installed
- One of the dns servers is non-responsive
- PS 4.0 not present
- Server name too long
- Windows firewall is disabled
- Application log size
- X errors in app/sys log?
- Av exclusions (how to test? Just generate the list for manual verification I guess.)
- Exchange Server DNS name resolution failure
- More than x users logging in interactively
- **WSSRV004:** Pagefile min and max size
- **WSSRV005:** System managed Pagefile
- **WSSRV006:** Pagefile size not over 32GB +10MB

Hardware

- Exchange server has less than X RAM (or more than y)
- Exchange server has less than X cpu core (or more than y)
- Exchange server has less than x cpu sockets (or more than y)
- **HW001:** Detect VMware/hyperv and reference kb support page
- **HW002:** Power Plan is set to High Performance

Network

- Multiple default gateways detected
- Computer is using WINS
- Nic teaming is enabled
- Ipv6 is disabled
- **NET001:** Power Management is disabled on NICs


Exchange Server (Per-Server)

- **EXSRV001:** Exchange 2010 or earlier present.
- **EXSRV002:** Exchange Server is missing the latest sp/ru/cu
- Multi-role not used per PA
- Average LDAP read latency has exceeded 50 milliseconds
- Maximum LDAP read latency has exceeded 100 milliseconds
- Average LDAP search latency has exceeded 50 milliseconds
- Maximum LDAP search latency has exceeded 100 milliseconds
- DSAccess reports that this Active Directory server is not functional
- DSAccess reports that this Active Directory server is not synchronized with the rest of the topology
- DSAccess reports that this Active Directory server is taking longer than 2 seconds to respond to LDAP requests
- At least one diagnostic logging is enabled (or not set to default level)
- PDC emulator is not excluded from DSAccess topology (does anyone do this?)
- SiteName is hard-coded
- Check for other hard-coded stuff?
- The System Attendant homeMDB attribute is missing

 
Client Access

- Certificates
	- SSL cert is from public CA (or at least the cert bound to front end site in IIS is)
	- Key length at least 2048 bits
	- Expiring SSL certs (how long until it will expire)
	- **CAS003**: SSL3 protocol support (should be disabled)
	- **CAS004**: RC4 cipher support (should be disabled)
	- Certificate Principal Mismatch (We should validate against vdir configs not hostname)
	- Ssl offload in use
	- Qualys SSL Lab test grade via API (I have a script for this)
- CAS namespace healthcheck using http://exchangeserverpro.com/testing-exchange-server-2013-client-access-server-health-with-powershell/
	- **CAS001**: Check if multiple namespaces exist for a protocol within the same AD site
	- **CAS002**: Check that CAS URLs don't contain server FQDNs (all protocols checked)
	- TTL on CAS namespace(s) DNS entries is too high (should be low to allow fast propagation of changes)
- OWA
	- UPN logon format is in use (recommended to use UPN logon format)
	- Authentication method matches with ECP vdir (should match)
- POP service:
	- **POP001**: POP service(s) running? (Info only)
	- **POP002**: POP disallows plain text login (should be disallowed)
	- **POP003**: POP protocol logging disabled (should be disabled due to lack of automatic cleanup)
	- **POP004**: X509.CertificateName configured (should be configured and should be a name that is on the cert)
- If IMAP service enabled:
	- IMAP disallows plain text login (should be disallowed)
	- IMAP protocol logging disabled (should be disabled)
	- X509.CertificateName configured


Databases

- **DB001**: Last backup not recent (I have a script for this)
- Database dismounted
- This database can be overwritten by a restore checked
- Recovery database present
- Databases not on refs (2016 only)
- Any databases have circular logging enabled (alert if single copy DB has circ logging enabled)
- Databases have no quotas configured (should warn because it allows uncontrolled growth)
- Deleted item retention not enabled (should be enabled)
- Deleted mailbox retention not enabled (should be enabled)
- Low disk space for database volume
- Low disk space for transaction log volume
- Exchange database size exceeds 200GB


 
Database Availability Groups (Per DAG)

- Configuration
	- Any DAG with 2 or more members that doesn't have DAC Mode enabled and doesn't use third party hardware replication (DAC mode is recommended in those cases)
	- DAG does not have alternate witness config defined
	- quorum is missing someone (per cluster config)
	- dag member is not accessable (per network test)
	- Cluster Node Windows build number does not match first node
	- Cluster Node Windows service pack version does not match first node
	- DAG has multiple versions of exchange (pauls observation)
	- Non-even number of dag nodes per PA
	- Dumb quorum configuration
	- All Dag members in same site (PA thing)
	- Custom quorum voting
	- Cluster management point in use
	- refs volumes present but DAG filesystem not set to refs
- Database high availability
	- Dag doesn’t have 4 copies (PA)
	- Dag doesn’t have lagged copy (PA)
	- Any databases in the DAG have only 1 copy 
	- Any databases in the DAG have only 2 copies but more than 2 DAG members exist (why not have more than 2 in that case?)
	- Any DAG members or database copies are activation blocked (recommend using AutoActivationDisabledAndMoveNow instead)
	- DAG Activation Preferences not balanced (or at least output their current settings so can be reviewed for balance, I have scripts for this)
	- Database copy unhealthy / offline
	- Databases not evenly distributed
	- Auto database mount dial config not the same on all DAG members (recommended to be the same to allow BCSS to work as intended)
	- Auto database mount dial config set to lossless (may result in no DB copy mounting in a failover situation)
- DAG networking
	- DAG members not connected via 10GbE connections per PA
	- More than 2 1GbE dag networks
	- Any DAG network has IP ranges in the 169.254.x.x range (usually caused by management ports or unused interfaces)
	- Any DAG network has been detected as "misconfigured" by DAG network autoconfig
	- DAG network autoconfig is disabled (should be left enabled, having to disable it usually means misconfigured interfaces)
	- DAG network interfaces have wrong protocols enabled and TCP/IP configuration (which will cause DAG net autoconfig to fail)
	- Dag latency test (<500ms)
	- NLB used on cluster member


Transport

- Configuration
	- Maxrecipients is <x
	- Max receive/send is <x
	- Incoming and outgoing message size restriction
	- Potential Distribution Group Expansion Issues Found
	- External NDRs disabled for any remote domains (should be allowed per RFCs)
	- Auto-reply enabled for any remote domains (allows OoF to work right?)
	- Auto-forward enabled for any remote domains (should be disabled to prevent forwarding loops)

- Domains
	- Any accepted domains are not publicly resolvable (may indicate a .local or similar exists)
	- Any accepted domains have >2 MX records (flag due to lack of MX redundancy)

- Message Tracking
	- Message tracking not enabled (few reasons not to enable it)
	- Message tracking config not consistent on servers (I have a script for this)
	- Message tracking log drive capacity not sufficient (ie, less free space exists than potential max log data size)

- Hygiene
	- Open relay
	- Exchange anti-malware engine is disabled (flag because it should be enabled unless they're using a third party product)
	- Scl threshold is <x, >y
	- Any accepted domains missing an SPF record (SPF should exist, but not sure if we can validate the record itself)

- Connectors
	- Send Connector Disabled
	- This send connector is not consistent with global config limits
	- This receive connector is not consistent with global config limits
	- This send connector is using custom dns, is the DNS responding?
	- cannot detect an SMTP or Send connector that has an address space of *
	- Protocol logging not enabled on connectors (no reason not to enable it)

- Health
	- Frozen Queues Detected
	- Categorizer queue length beyond threshold
	- Recent back pressure events, or count of recent BP events (indicating resource exhaustion)
	


Mobile

- Any mobile device policy allows non-provisionable devices (indicates weak/default policy in use)
- Any mobile device policy does not enforce PIN/passcode (indicates weak/default policy in use)
- Any mobile device policy does not enforce device encryption (indicates weak/default policy in use)
- Any mobile device policy will automatically remote wipe device after X failed login attempts (just not a good idea)

 
Journaling

- Database hosting a journal mailbox has hosts other mailboxes as well (other than health mailboxes) (a dedicated DB for journal mailbox is recommended)
- Database hosting a journal mailbox has indexing enabled (should be disabled due to high rate of change in journal mailboxes)
- Journal mailbox database has a quota (may cause journal items to be lost if fills up)


Address Lists/OAB

- address lists updates to 2007+? http://blogs.technet.com/b/exchange/archive/2007/01/11/3397719.aspx
- OAB hasn’t updated recently
- OAB hasn’t copied to CAS servers (not relevant to Ex2013/2016)
- Not all CAS servers are configured to distribute OABs
- OABs are still configured to use PF distribution
- More than one OABgen org mailbox within an AD Site

Recipients

- Single item retention isnt enabled for <number> recipients
- Cached credentials not disabled (?)
- large distribution groups that permit external/unauth'ed senders
- mailbox users with email address policy disabled
- distribution groups with NDR
- Mail-enabled non-universal groups present
- EAPs upgraded?


Public Folders

- Everyone security group is not denied the right to create top-level public folders
- More than 100 PF mailboxes exist
- Total user mailboxes / number of PF mailboxes is greater than 2000
- No PF mailboxes are excluded from serving heirarchy
- Primary PF mailbox contains PF content
- PF mailboxes co-exist in databases with other mailboxes
- One or more mailbox users have a default public folder mailbox that is not excluded from serving hierarchy
- One or more PF mailboxes exceed 80% of recommended maximum PF mailbox size (100Gb)
- One or more PF mailboxes are exempt from quotas


Security

- Any members of RBAC role groups have non-expiring passwords (baaaaad)
- Any members of RBAC role groups have aged passwords (baaaaad)
- Explicit ACLs exist on databases (indicates someone is granting themselves access to all mailboxes at the DB level)
- LinkedIn Directory Harvest blocked (scumbags)
- There are more than five administrators delegated at the organizational level

Hybrid

- A Hybrid configuration exists but some servers are running N-2 versions of Exchange