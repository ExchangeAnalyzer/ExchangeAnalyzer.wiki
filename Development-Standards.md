Exchange Analyzer is a community project with multiple contributors. It is also a young project, still taking shape as development continues. As such, some standards need to be applied to keep things running smoothly and maintain code quality as best we can.

These standards will evolve over time as development of Exchange Analyzer continues.

##Development Cycle

To maintain a consistent development cadence of approximately monthly releases, the following cycle will be used:

- Week 1: Project team conference call to discuss development, prioritize issues and new features, and agree on next milestone items. Most feedback and bug reports come in within 1 week of a release, so this call should take place about 1 week after the previous release.
- Week 2: Development of assigned tasks begins.
- Week 3: Development of assigned tasks concludes. Target end of week 3 to submit PRs for review.
- Week 4: Code reviews and PR merges. Release branch created and testing performed.
- Week 5: Publish the new release. Collect feedback.

##Code Standards

These code standards will continue to evolve over time. If you spot existing code that does not adhere new standards, and you think it warrants a rewrite of an existing test, then submit an issue for consideration at the next project team meeting.

###WMI/Registry Calls

Helper functions exist for making WMI or registry calls. The helper functions are designed to reduce the code footprint of tests, and ensure that mistakes to not proliferate across multiple tests through copy/paste code. These functions should be used instead of writing your own code (e.g. don't use Get-WMIObject).

*A link to Wiki documentation will be added here*

###Whitespace/Indentation

Use whitespace/indentation for code such as try/catch blocks and foreach loops. Readability is important so that your peers can easily review your code and spot bugs.

Example:

**Incorrect**

```
foreach ($Server in $ExchangeServers) { do something }
```

**Correct**

```
foreach ($server in $ExchangeServers)
{
     do something
}
```

##Descriptive Variable Names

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

###Tests.xml Comments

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

###Tests.xml Tags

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