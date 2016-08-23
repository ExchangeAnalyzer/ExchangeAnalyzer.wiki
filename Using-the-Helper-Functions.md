###THIS IS A DRAFT

The ExchangeAnalyzer module contains some helper functions to provide the capability to fetch registry and WMI information from servers, and store the information for-reuse between tests.

The goal of the helper functions is to allow the information to be collected in a standardized manner with appropriate error handling, without requiring individual tests to contain their own logic to retrieve and process the information. Over time the helper functions will be improved to be more robust and reliable.

##Helper Function Names
* Get-ExARegistryValue
* Get-ExAWmiObject
* Set-ExAServerProperty
* Get-ExAServerProperty

##Get-ExARegistryValue

Documentation to be completed.

##Get-ExAWmiObject

WMI information for a server can be retrieved using Get-ExAWmiObject. The parameters to use are:
* Computer (mandatory)
* Class (mandatory)
* Property (optional)
* Filter (optional)

The Class, Property, and Filter parameters correspond to the parameters of the same name used for Get-WmiObject.

###Example - Retrieve Win32_Service information about the Microsoft Exchange IMAP4 Service

```
[PS] C:\>Get-ExAWmiObject -Computer EX2013SRV1 -Class Win32_Service -Filter "Name='MSExchangeImap4'"

ExitCode  : 1077
Name      : MSExchangeImap4
ProcessId : 0
StartMode : Manual
State     : Stopped
Status    : OK
```

##Set-ExAServerProperty

Documentation to be completed.

##Get-ExAServerProperty

Documentation to be completed.