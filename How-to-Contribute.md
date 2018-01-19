# How to Contribute

**Note that active development of Exchange Analyzer has ended. However, this documentation is being retained for reference purposes.**

Exchange Analyzer is an open source, community-driven software project. Our development guidelines are a work in progress as the project grows, so please be patient with us. If you have any questions or suggestions, let us know at feedback@exchangeanalyzer.com.

All contributions are welcome.

You can contribute to the development of the Exchange Analyzer by:

- Running Exchange Analyzer in your own environments
- Providing feedback to the developers for bugs or issues you encountered. Issues can be raised in Github, or email feedback@exchangeanalyzer.com
- Requesting tests that you think should be included in the Exchange Analyzer
- Writing tests yourself, or contributing code to fix bugs

The suggested development workflow is:

1. Create an Issue for development of your test
2. Create a fork of the development branch of the repository
3. Make your changes to the forked version and perform your testing
4. Submit a pull request to the development branch

If you are new to using Github [here are some tips to get you started](http://paulcunningham.me/git-workflow-powershell-scripting/).

## Creating Issues for Development of New Tests

We are tracking all development tasks as Issues on GitHub. Issues allow us to maintain conversations for each tests, and track development items against milestones.

If you would like to write a test please look at the [[proposed tests]] first. If you see a test you like, raise an Issue requesting that you be assigned that test. If you have a new test in mind, raise an Issue with that suggestion. 

The core team will help you with assigning a Test ID to the test. However, in the interim you can begin developing your test following the example test format provided in the \Examples folder of the repository.

## Creating a Fork of the Repository

Fork the repository so that you can work on your own copy of the code. For more information on forking see [Github help](https://help.github.com/articles/fork-a-repo/).

## Writing Your Test

Your test should run independently of other tests. If your test will use data that other tests will also rely on (e.g. the output of Get-ExchangeCertificate, or Get-SendConnector) look for variables in Run-ExchangeAnalyzer.ps1 that already contain that data. If they do not exist, then you can add them to Run-ExchangeAnalyzer.ps1 as part of your test development and include them in your pull request.

For more detail on how the Exchange Analyzer works read the [Development Overview](https://github.com/cunninghamp/ExchangeAnalyzer/wiki/Development-Overview) and the [Development Standards](https://github.com/ExchangeAnalyzer/ExchangeAnalyzer/wiki/Development-Standards).

## Submitting a Pull Request

When your code for tests or bug fixes is ready, create a pull request in GitHub. Make sure your pull request is for the **development** branch of the repository, not master.

Your pull request may not be accepted immediately. We'll to our best to review it quickly and provide feedback. We may need to defer it for a later release, or it may need to go through some revisions before it is accepted.