# .NET Framework Version

***
_Exchange Analyzer is no longer in active development. You can maintain Exchange Analyzer's reporting accuracy by:_

- _Updating the build numbers XML file after each quarterly release using this script_
- _Manually updating the /Data/NETFXSupportMatrix.csv file to match the Exchange Supportability Matrix_
***
Check if Exchange Servers are running a supported and recommended version of the .NET Framework. This test only compares to the supported scenarios listed on the [Exchange Server Supportability Matrix](https://technet.microsoft.com/en-us/library/ff728623(v=exchg.150).aspx).

- If you are running a version of Exchange that is not currently in support the test will report it as unknown or unsupported. You will also see the out of date Exchange version reported in the Build Numbers test of the Exchange Analyzer report.
- If your .NET Framework version is reported as "Unknown" you should manually verify it against the Exchange Supportability Matrix as it's possible you are running an unsupported version. If you find that the report is a false positive please send the details including your HTML report and PowerShell output to feedback@exchangeanalyzer.com.

## Best Practice

For performance, stability and supportability reasons, Exchange Server is supported to run on servers with specific versions of the .NET Framework installed. It is not always supported to run on the latest version of .NET Framework, so you should not assume that all .NET Framework updates should be installed.
- [Exchange Server Supportability Matrix (refer to the Microsoft .NET Framework section)](https://technet.microsoft.com/en-us/library/ff728623(v=exchg.150).aspx)
- [On .NET Framework 4.6.1 and Exchange compatibility](https://blogs.technet.microsoft.com/exchange/2016/02/10/on-net-framework-4-6-1-and-exchange-compatibility/)

## What To Do

If your version of Exchange is out of support you should upgrade your Exchange server.

If your version of .NET Framework is unsupported you should update .NET Framework.

If you have installed .NET Framework versions or updates that are not yet supported, then you should uninstall them from the server.

If you need to upgrade both Exchange and .NET Framework then you should use the [Exchange Server Supportability Matrix](https://technet.microsoft.com/en-us/library/ff728623(v=exchg.150).aspx) to determine an upgrade path that will maintain you within supported scenarios.

## Exceptions

The Exchange build number for Edge Transport servers may be incorrectly reported if you have not updated your Edge Subscription after installing cumulative updates on the Edge Transport server. This might result in a false positive.