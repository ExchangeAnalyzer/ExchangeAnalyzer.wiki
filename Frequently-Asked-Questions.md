#Exchange Analyzer FAQ

Here are the frequently asked questions about the Exchange Analyzer tool. If your question is not answered here you can email feedback@exchangeanalyzer.com.

- [Why do I get a warning about Get-ClientAccessServer being deprecated?](#why-do-I-get-a-warning-about-get-clientaccessserver-being-deprecated)

##Why do I get a warning about Get-ClientAccessServer being deprecated?

This warning does not impact the operations of the Exchange Analyzer.

Exchange Server 2016 no longer has a Client Access server role. All of the Client Access server functionality from Exchange Server 2013 has been merged into the Mailbox server role for Exchange 2016. As such, a new cmdlet Get-ClientAccessService exists for Exchange 2016. However, the Get-ClientAccessServer cmdlet is also included, with the warning that it has been deprecated and may be removed in future.