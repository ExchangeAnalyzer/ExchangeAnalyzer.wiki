The ExchangeAnalyzer module contains some helper functions to provide the capability to fetch registry and WMI information from servers, and store the information for-reuse between tests.

The goal of the helper functions is to allow the information to be collected in a standardized manner with appropriate error handling, without requiring individual tests to contain their own logic to retrieve and process the information. Over time the helper functions will be improved to be more robust and reliable, which benefits all tests that use registry or WMI information.

## Helper Function Names
* Get-ExARegistryValue
* Get-ExAWmiObject
* Set-ExAServerProperty
* Get-ExAServerProperty

## Get-ExARegistryValue

To retrieve a registry value use the Get-EXaRegistryValue function. The parameters to use are:

- Host (mandatory)
- Hive (mandatory)
- Key (mandatory)
- Value (mandatory)

**Example - Retrieve the .NET Framework release value for .NETFX version 4.x.x from the registry**
```
$NetFxRelease = Get-ExARegistryValue -Host $ServerName -Hive LocalMachine -Key 'SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full' -Value 'Release'
```

## Get-ExAWmiObject

WMI information for a server can be retrieved using Get-ExAWmiObject. The parameters to use are:
* Computer (mandatory)
* Class (mandatory)
* Property (optional)
* Filter (optional)

The Class, Property, and Filter parameters correspond to the parameters of the same name used for Get-WmiObject.

#### Example - Retrieve Win32_Service information about the Microsoft Exchange IMAP4 Service

```
[PS] C:\>Get-ExAWmiObject -Computer EX2013SRV1 -Class Win32_Service -Filter "Name='MSExchangeImap4'"

ExitCode  : 1077
Name      : MSExchangeImap4
ProcessId : 0
StartMode : Manual
State     : Stopped
Status    : OK
```

The information can be stored in a variable for re-use and for writing to a property bag.

```
$IMAPServices = @("MSExchangeImap4","MSExchangeImap4BE")
foreach ($IMAPService in $IMAPServices)
{
    $Service = Get-ExAWMIObject -Computer $Server -Class Win32_Service -Filter "Name='$($IMAPService)'"
 
    Set-ExAServerProperty -Server $Server -Property "$($Service)State" -Value $Service.State
    Set-ExAServerProperty -Server $Server -Property "$($Service)StartMode" -Value $Service.StartMode               
                
    $tmpString = "$($Server): $($Service.Name) is $($Service.State) (Start Mode: $($Service.StartMode))"
    Write-Verbose $tmpString
    $InfoList += $tmpString
}
```

## Set-ExAServerProperty

An example of setting a property in a server property bag is included in the demonstration of Get-ExAWmiObject above. The parameters to use are:
* Server (mandatory)
* Property (mandatory)

```
Set-ExAServerProperty -Server $Server -Property "$($Service)State" -Value $Service.State
```

More complex usage of Set-ExAServerProperty can also be applied by calling other helper functions.

#### Example - Retrieving registry values and storing them as properties in a server property bag

```
foreach ($s in $ExchangeServers)
{
    Set-ExAServerProperty -Server $s.Name -Property 'ExchangeInstallPath' -Value (Get-ExARegistryValue -Host $s.Name -Hive LocalMachine -Key 'SOFTWARE\Microsoft\ExchangeServer\V15\Setup' -Value 'MsiInstallPath')
}
```

## Get-ExAServerProperty

To recall a server property use the Get-ExAServerProperty function. The parameters to use are:
* Server (mandatory)
* Property (mandatory)

**Example - Retrieve the BuildDescription property for the server**
```
Get-ExAServerProperty -Server $Server -Property "BuildDescription"
```