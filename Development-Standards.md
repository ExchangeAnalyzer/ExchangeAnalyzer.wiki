Exchange Analyzer is a community project with multiple contributors. It is also a young project, still taking shape as development continues. As such, some standards need to be applied to keep things running smoothly and maintain code quality as best we can.

These standards will evolve over time as development of Exchange Analyzer continues. If you have comments or suggestions you can email feedback@exchangeanalyzer.com.

- [Development Cycle](#development-cycle)
- [Code Standards](#code-standards)
  - [Keep Run-ExchangeAnalyzer.ps1 as small as possible](#keep-run-exchangeanalyzerps1-as-small-as-possible)
  - [WMI/Registry calls](#wmiregistry-calls)
  - [Whitespace/Indentation](#whitespaceindentation)
  - [Descriptive Variable Names](#descriptive-variable-names)
  - [Tests.xml Comments](#testsxml-comments)
  - [Tests.xml Tags](#testsxml-tags)
  - [Verbose Output](#verbose-output)
  - [Handle Errors and Exceptions](#handle-errors-and-exceptions)
  - [Comment your Code](#comment-your-code)
  - [Test your Code](#test-your-code)
  - [PSScriptAnalyzer and PowerShell Best Practices](#psscriptanalyzer-and-powershell-best-practices)

## Development Cycle

To maintain a consistent development cadence of approximately monthly releases, the following cycle will be used:

- Week 1: Project team discussion, prioritize issues and new features, and agree on next milestone items. Most feedback and bug reports come in within 1 week of a release, so this discussion should take place about 1 week after the previous release.
- Week 2: Development of assigned tasks begins.
- Week 3: Development of assigned tasks concludes. Target end of week 3 to submit PRs for review.
- Week 4: Code reviews and PR merges. Release branch created and testing performed.
- Week 5: Publish the new release. Collect feedback.

## Code Standards

These code standards will continue to evolve over time. If you spot existing code that does not adhere new standards, and you think it warrants a rewrite of an existing test, then submit an issue for consideration at the next project team meeting.

### Keep Run-ExchangeAnalyzer.ps1 as Small as Possible

The main script file, Run-ExchangeAnalyzer.ps1, should be kept as small as possible.

Sometimes it is necessary to add code to Run-ExchangeAnalyzer.ps1 to collect information that will be used by multiple tests.

For example the database tests rely on Get-MailboxDatabase being run, and it would be inefficient to add Get-MailboxDatabase to multiple tests, so it is added to Run-ExchangeAnalyzer.ps1 instead.

```
Write-Progress -Activity $ProgressActivity -Status "Get-MailboxDatabase" -PercentComplete 2
$ExchangeDatabases = @(Get-MailboxDatabase -Status -ErrorAction STOP)
Write-Verbose "$($ExchangeDatabases.Count) databases found."
```

However, if collection of data requires many lines of code to be run, with error handling and other logic included, consider adding it to the ExchangeAnalyzer module as a function instead, and then run the function in the main script.

### WMI/Registry Calls

Helper functions exist for making WMI or registry calls. The helper functions are designed to reduce the code footprint of tests, and ensure that mistakes to not proliferate across multiple tests through copy/paste code. These functions should be used instead of writing your own code (e.g. don't use Get-WMIObject).

- [Helper functions documentation](https://github.com/ExchangeAnalyzer/ExchangeAnalyzer/wiki/Using-the-Helper-Functions)

### Whitespace/Indentation

Use whitespace/indentation for code such as try/catch blocks and foreach loops. Readability is important so that your peers can easily review your code and spot bugs.

Example:

**Incorrect**

```
foreach ($Server in $ExchangeServers) { do something }
```

**Correct**

```
foreach ($server in $ExchangeServers) {
     do something
}
```

### Descriptive Variable Names

Use descriptive variable names that will make sense when any line of code is read in isolation.

Example:

**Incorrect**

```
foreach ($i in $ExchangeServers)
```

**Incorrect**

```
$name = $Server.Name
```

**Correct**

```
foreach ($Server in $ExchangeServers)
```

**Correct**

```
$ServerName = $Server.Name
```

This also applies to variables with true/false values such as $Success. On it's own, this line is ambiguous:

```
$Success = $true
```

This is clearer:

```
$SSLv3Enabled = $true
```

### Tests.xml Comments

The comments in Tests.xml are used in the final report, and can refer to one server or multiple servers. Write comments for tests that make sense for either context.

Example:

**Incorrect**

```
The mailbox database is not mounted.
```

**Correct**

```
One or more mailbox databases are not mounted.
```

### Tests.xml Tags

In the Tests.xml file use open and closing tags for all comments, even those that are not being used by that test.

Example:

**Incorrect**

```
<Test>
	<Id>TEST001</Id>
	<Category>Examples</Category>
	<Name>Example Test Name</Name>
	<Description>This is an example test.</Description>
	<IfInfoComments/>
	<IfPassedComments>The example test has passed.</IfPassedComments>
	<IfWarningComments/>
	<IfFailedComments>The example test has failed.</IfFailedComments>
</Test>
```

**Correct**

```
<Test>
	<Id>TEST001</Id>
	<Category>Examples</Category>
	<Name>Example Test Name</Name>
	<Description>This is an example test.</Description>
	<IfInfoComments></IfInfoComments>
	<IfPassedComments>The example test has passed.</IfPassedComments>
	<IfWarningComments></IfWarningComments>
	<IfFailedComments>The example test has failed.</IfFailedComments>
</Test>
```

### Verbose Output

Use Write-Verbose to provide output while the script is running. This can also help with bug reports to identity where in a test a failure occurred.

*A [logging function is planned for development](https://github.com/ExchangeAnalyzer/ExchangeAnalyzer/issues/50) that will allow us to use a single command to write verbose output as well as write information to a log file for troubleshooting purposes.*

### Handle Errors and Exceptions

Use try/catch blocks to handle errors when running PowerShell cmdlets.

```
try
{
   $ServiceStatus = (Get-Service foo -ErrorAction STOP).Status
}
catch
{
   Write-Warning $_.Exception.Message
   $ServiceStatus = $_.Exception.Message
}
```

If try/catch can't be used, write your own error handling logic to account for cases other than the success/fail or true/false result you're testing for.

For example, if your test is checking the status of a service, it's natural to code for the cases of Running and Stopped. But you should also write code that will handle a situation where the service status could not be retrieved at all. Switch statements are useful in this type of situation.

For example:

```
$ServiceStatus = (Get-Service foo).Status

Switch ($ServiceStatus)
{
   "Running" {Write-Host "Service is running."}
   "Stopped" {Write-Host "Service is stopped."}
   default {Write-Host "Service is neither running nor stopped."}
}
```

### Comment your Code

Please write comments in your code to assist code reviewers with understanding what you have written, and how it is intended to work.

### Test your Code

Before submitting a PR you should test your code in the following ways:

1. Run in the Exchange Management Shell on Exchange 2016
2. Run in the Exchange Management Shell on Exchange 2013
3. Run in a PS Remoting session to Exchange 2016
4. Run in a PS Remoting session to Exchange 2013

During testing, also test your error handling by doing things like shutting down one server, or stopping a relevant service (e.g. stop the Information Store service on a Mailbox server when running database tests).

### PSScriptAnalyzer and PowerShell Best Practices

The PSScriptAnalyzer tool will report on what are considered to be PowerShell best practices. Some of the best practices are good, and some of them do not need to be strictly adhered to. As such, we do not adhere to all of the recommendations of PSScriptAnalyzer.

However, we do adhere to obvious PowerShell best practices such as use of aliases.

For example:

*Incorrect*

```
$ExchangeServers | ? {$_.AdminDisplayVersion -like "*14.*"}

```

*Acceptable*

```
$ExchangeServers | Where {$_.AdminDisplayVersion -like "*14.*"}

```

*Not Required*

```
$ExchangeServers | Where-Object -FilterScript {$_.AdminDisplayVersion -like "*14.*"}

```