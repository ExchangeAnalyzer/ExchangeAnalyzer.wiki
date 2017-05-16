# Exchange Analyzer FAQ

Here are the frequently asked questions about the Exchange Analyzer tool. If your question is not answered here you can email feedback@exchangeanalyzer.com and include the HTML report file and the -verbose output from your environment.

- [Why doesn't Exchange Analyzer support Exchange Server 2010 or earlier?](#why-doesnt-exchange-analyzer-support-exchange-server-2010-or-earlier)
- [A test has failed but I don't think it should have/I don't understand why?](#a-test-has-failed-but-i-dont-think-it-should-havei-dont-understand-why)
- [Script error: The script cannot be run because the following modules are missing: ExchangeAnalyzer](#script-error-the-script-cannot-be-run-because-the-following-modules-are-missing-exchangeanalyzer)
- [Why do I get a warning about Get-ClientAccessServer being deprecated?](#why-do-I-get-a-warning-about-get-clientaccessserver-being-deprecated)
- [Why do I get an error about the ActiveDirectory module not being installed?](#why-do-i-get-an-error-about-the-activedirectory-module-not-being-installed)

## Why doesn't Exchange Analyzer support Exchange Server 2010 or earlier?

Best practices analyzers are already provided by Microsoft for Exchange Server 2010 and earlier. We're not trying to re-invent existing tools, especially for products that are declining in use.

## A test has failed but I don't think it should have/I don't understand why?

Tests may fail if:

* Your environment genuinely doesn't meet the recommended practice for that item
* You have made a deliberate decision to deviate from best practices in your environment
* The test encountered an unexpected error

If you think a test has failed incorrectly, or disagree with the recommended practice, send an email to feedback@exchangeanalyzer.com and include the HTML report file and the -verbose output from your environment.

## Script error: The script cannot be run because the following modules are missing: ExchangeAnalyzer

While running the script you receive an error message:

> The script 'Run-ExchangeAnalyzer.ps1' cannot be run because the following modules that are specified by the "#requires" statements of the script are missing: ExchangeAnalyzer.

Refer to the installation instructions and ensure that you have copied the PowerShell module to the correct path. You may also need to right-click the module file, select properties, and unblock it because it was downloaded from the internet.

![](https://exchangeserverpro.com/images/exchangeanalyzer/module-error.png)

## Why do I get a warning about Get-ClientAccessServer being deprecated?

This warning does not impact the operations of the Exchange Analyzer.

Exchange Server 2016 no longer has a Client Access server role. All of the Client Access server functionality from Exchange Server 2013 has been merged into the Mailbox server role for Exchange 2016. As such, a new cmdlet Get-ClientAccessService exists for Exchange 2016. However, the Get-ClientAccessServer cmdlet is also included, with the warning that it has been deprecated and may be removed in future.

## Why do I get an error about the ActiveDirectory module not being installed?

Some of the tests rely on PowerShell cmdlets that are provided by the Active Directory module. To install the Active Directory module run:

```
Install-WindowsFeature RSAT-AD-PowerShell
```