### Project Goal:
Develop a free, open source tool that analyzes various configurations of an Exchange Server 2016 organization and compares their values to documented best practices, displaying these results and supporting guidance to the user.

### User Interface
* EMC 2016 & PS Remoting
* _FUTURE: GUI_

### Output
* HTML file (auto-open)
* XML file
* _FUTURE: GUI_

### Tool Components
* Analysis Engine
* Rules
* Output engine
* Documentation

### Environment Requirements & Boundaries
* Any number of Exchange 2016 Mailbox servers
* _FUTURE: Exchange 2016 Edge Transport servers_
* PowerShell 4.0 (No dependency on ActiveDirectory or other optional modules)
* _FUTURE: Coexistence with Exchange 2013 & 2010_
* BPA must be run from a domain-joined computer

### Release Strategy
1. Limited to project members during development
2. Prototype shared with MVPs/MCMs for feedback.
3. Upload to TechNet / make GitHub site public (Please don't discuss publicly until this time)

### Proposed Schedule
* Prototype: December 1st 2015