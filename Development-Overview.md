#Exchange Analyzer Development Overview

The goal of the Exchange Analyzer project is to develop a free, open source tool that analyzes various configurations of an Exchange Server 2013/2016 organization and compares their values to documented best practices, displaying these results and supporting guidance to the user.

###Table of Contents
- [Environment Requirements and Boundaries](#environment-requirements-and-boundaries)
- [User Interface](#user-interface)
- [Output](#output)
- [Exchange Analyzer Components](#exchange-analyzer-components)
- [How to Add a New Test](#how-to-add-a-new-test)
- [Releases and Branches](#releases)
- [Future Development Considerations](#future-development-considerations)

##Environment Requirements and Boundaries

The Exchange Analyzer is expected to work with the following requirements:

- Any number of:
	- Exchange Server 2013 Client Access or Mailbox servers
	- Exchange Server 2016 Mailbox servers 
- Exchange Management Shell
- PowerShell 4.0
- Running from a domain-joined computer

##User Interface

The Exchange Analyzer runs in the Exchange Management Shell. Verbose output and warning messages are displayed when applicable.

##Output

The results of the Exchange Analyzer tests are output to a HTML file that is auto-opened in Internet Explorer.

##Exchange Analyzer Components

###Main Script
The main script is Run-ExchangeAnalyzer.ps1. This script will collect information about the Exchange environment and then iterate through the tests.

Tests should make use of information collected in standard variables in the main script, e.g. **$ExchangeServers** contains the results of *Get-ExchangeServer*, so you do not need to run *Get-ExchangeServer* multiple times in different tests.

###PowerShell Module
The ExchangeAnalyer PowerShell module contains helper functions that are used by other tests, or that collect information into a variable to be used by other tests. For example, the *Get-TestResultObject* function is called by every test to roll a custom object representing the results of that test.

###Data
The Data folder contains XML files that are used by the main script.

The *Tests.xml* file contains information about each test. If a test is not added to the Tests.xml file, then that test will not be performed when the main script is run.

###Tests
Each test is a standalone PowerShell script named according to the test ID. If a test is added to the *Tests.xml* file then the script will look for a matching script file in the Tests folder. If no matching script file is found then that test will not be performed.

**Tip:** Removing all other tests from the \Tests folder will make your development faster because the missing tests will be skipped.

##How to Add a New Test

To add a new test to the Exchange Analyzer:

1. Create a branch off the Development branch for the test you are creating
2. Request or allocate a test ID, and update the Wiki pages ([Proposed Tests](https://github.com/cunninghamp/ExchangeAnalyzer/wiki/Proposed-Tests), and [Exchange Analyzer Tests](https://github.com/cunninghamp/ExchangeAnalyzer/wiki/Exchange-Analyzer-Tests))
3. Create the test
	- Add TESTID.ps1 to the \Tests folder
	- Write your code in TESTID.ps1
	- Add details of the test to Tests.xml
	- Perform testing/debugging
4. Submit a pull request

An example test file is included in the \Examples folder of the repository.

    #This is your test
    Function Run-TESTID()
    {
    $TestID = "TESTID"
    Write-Verbose "----- Starting test $TestID"
    
    $PassedList = @()
    $FailedList = @()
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
      -ErrorList $ErrorList `
      -Verbose:($PSBoundParameters['Verbose'] -eq $true)
    
    return $ReportObj
    }
    
    Run-TESTID



##Releases and Branches

The Master branch of the Github repository will always contain the latest, tested code that is expected to work well in most environments. That said, Master may still contain bugs due the variety of Exchange environments in the field. Master is used to generate releases, and releases will be uploaded to the TechNet Script Gallery as well.

The Development branch is where ongoing development and testing takes place.

Branches, or forks, off Development are used to create individual tests, bug fixes, or feature changes.

For more information see [A Successful Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/).


##Future Development Considerations

- Support for Edge Transport servers
- Support for Office 365 Hybrid Configurations
- Graphical interface
- XML output
- Verbose/diagnostic log file output
- Word/DOCX or PDF output for presentation
- Custom RBAC role encompassing minimum rights required to run the tool