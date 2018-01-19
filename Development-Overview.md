# Exchange Analyzer Development Overview

**Note that active development of Exchange Analyzer has ended. However, this documentation is being retained for reference purposes.**

The goal of the Exchange Analyzer project is to develop a free, open source tool that analyzes various configurations of an Exchange Server 2013/2016 organization and compares their values to documented best practices, displaying these results and supporting guidance to the user.

### Table of Contents
- [Environment Requirements and Boundaries](#environment-requirements-and-boundaries)
- [User Interface](#user-interface)
- [Output](#output)
- [Exchange Analyzer Components](#exchange-analyzer-components)
- [How to Add a New Test](#how-to-add-a-new-test)
- [Releases and Branches](#releases)
- [Future Development Considerations](#future-development-considerations)

## Environment Requirements and Boundaries

The Exchange Analyzer is expected to work with the following requirements:

- Any number of:
	- Exchange Server 2013 Client Access or Mailbox servers
	- Exchange Server 2016 Mailbox servers 
- Exchange Management Shell **and** PS Remoting
- PowerShell 4.0
- Running from a domain-joined computer

## User Interface

The Exchange Analyzer runs in the Exchange Management Shell. Verbose output and warning messages are displayed when applicable.

## Output

The results of the Exchange Analyzer tests are output to a HTML file that is auto-opened in Internet Explorer.

## Exchange Analyzer Components

### Main Script
The main script is Run-ExchangeAnalyzer.ps1. This script will collect information about the Exchange environment and then iterate through the tests.

Tests should make use of information collected in standard variables in the main script, e.g. **$ExchangeServers** contains the results of *Get-ExchangeServer*, so you do not need to run *Get-ExchangeServer* multiple times in different tests.

If you need to suggest a new standard variable that will serve multiple tests, please do so by including it in your pull request. If the commands required to collect the data are greater than a single cmdlet, consider adding it as a function to the PowerShell module instead.

The overriding goal is to keep the main script, Run-ExchangeAnalyzer.ps1, as lean as possible.

### PowerShell Module
The ExchangeAnalyer PowerShell module contains helper functions that are used by other tests, or that collect information into a variable to be used by other tests. For example, the *Get-TestResultObject* function is called by every test to roll a custom object representing the results of that test.

### Data
The Data folder contains XML files that are used by the main script.

The *Tests.xml* file contains information about each test. If a test is not added to the Tests.xml file, then that test will not be performed when the main script is run.

### Tests
Each test is a standalone PowerShell script named according to the test ID. If a test is added to the *Tests.xml* file then the script will look for a matching script file in the Tests folder. If no matching script file is found then that test will not be performed.

**Tip:** Removing all other tests from the \Tests folder will make your development faster because the missing tests will be skipped.

## How to Add a New Test

The suggested development workflow is on the [[How to Contribute]] page of this Wiki. Please familiarize yourself with our [Development Standards](https://github.com/ExchangeAnalyzer/ExchangeAnalyzer/wiki/Development-Standards) as well.

A test should be one of two types:
- A Passed/Info test, where the possible results are Passed or Info. Your test logic should add items to $passedlist or $infolist only. The report may still show a warning result if an unexpected error occurs. An example of this type of test is the check for Exchange 2010 or earlier servers, to flag as an "Info" result that those servers will not be analyzed.
- A Passed/Warning/Failed test, where the possible results are Passed, Warning, or Failed. Your test logic should add items to $passedlist, $warninglist, or $failed list only. An example of this type of test is the check for database backup time stamps.

An example test file is included in the \Examples folder of the repository with the following sample code to get you started.


    #This is your test
    Function Run-TESTID()
    {
        [CmdletBinding()]
        param()

        $TestID = "TESTID"
        Write-Verbose "----- Starting test $TestID"

        $PassedList = @()
        $FailedList = @()
        $WarningList = @()
        $InfoList = @()
        $ErrorList = @()

        #Your test logic goes here and populates the results
        $PassedList += "Foo"
        $FailedList += "Bar" #An empty failed list will result in a test passing.
        #Add any errors to $ErrorList

        #Roll the object to be returned to the results
        $ReportObj = Get-TestResultObject -ExchangeAnalyzerTests $ExchangeAnalyzerTests `
                                          -TestId $TestID `
                                          -PassedList $PassedList `
                                          -FailedList $FailedList `
                                          -WarningList $WarningList `
                                          -InfoList $InfoList `
                                          -ErrorList $ErrorList `
                                          -Verbose:($PSBoundParameters['Verbose'] -eq $true)

        return $ReportObj
    }

    Run-TESTID

## Releases and Branches

The Master branch of the Github repository will always contain the latest, tested code that is expected to work well in most environments. That said, Master may still contain bugs due the variety of Exchange environments in the field. Master is used to generate releases, and releases will be uploaded to the TechNet Script Gallery as well.

The Development branch is where ongoing development and testing takes place. Your pull requests should be to the development branch, not master.

Branches, or forks, off Development are used to create individual tests, bug fixes, or feature changes.

For more information see [A Successful Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/).


## Future Development Considerations

- Support for Edge Transport servers
- Support for Office 365 Hybrid Configurations
- Graphical interface
- XML output
- Verbose/diagnostic log file output
- Word/DOCX or PDF output for presentation
- Custom RBAC role encompassing minimum rights required to run the tool