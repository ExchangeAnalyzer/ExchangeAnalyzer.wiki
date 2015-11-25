## Test Processing Engine
The Exchange Analyzer engine processes the results of multiple tests and prepares the results for the "_output engine_". Each test is [ACIDic](https://en.wikipedia.org/wiki/ACID) and expects the results in the following PSCustomObject format:

    #Conduct Test 14
    
    <#
    Pseudocode
    1) Go check all X servers for Y
    2) Record servers in $PassedList14 or $FailedList14
    #>
     
    $Test14 = @{
       TestName = "Check Mailbox servers for sufficient RAM"
        PassedTest = $false
        IfPassedComments = "Servers $PassedList14 meet the minimum memory requirements for a Mailbox Role"
        IfFailedComments = "Server $FailedList14 does not have 8GB of memory, which is the minimum requirement for the Mailbox Role."
        UrlReference = "https://technet.microsoft.com/en-us/library/aa996719(v=exchg.160).aspx"
        } 

## Tests
Below are the tests performed, with their corresponding URLReference and ID. URLReferences should support the test, either by backing up the claim (i.e. "Mailbox servers should have at least 8GB RAM") and/or providing more detail to the user.

| DisplayName| URLReference|ID|Author|
|:---:|:---:|:---:|:---:|
|Check Mailbox servers for sufficient RAM|https://technet.microsoft.com/en-us/library/aa996719(v=exchg.160).aspx| 14|Mike Crowley|
|Check Something Else|https://technet.microsoft.com|15|John Doe|
|Yet another test|https://technet.microsoft.com|16|Jane Doe|


### Active Directory

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| AD001 | AD Server down or unreachable | | | Not implemented | Not assigned |
| AD002 | AD server memory | An Active Directory server has less than 4GB of memory allocated | | Not implemented | Not assigned |
| AD003 | FSMO role availability | All FSMO role holders are reachable | | Not implemented | Not assigned |

### Exchange Organization

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| ORG001 | Split Permissions | Split-permission model not used. | | Not implemented | Not assigned |

### Windows Operating System

| ID | Name | Description | Reference | Status | Author |
|:---:|:---:|:---:|:---:|:---:|:---:|
| OS001 | Free Space on C: | Free space on the C: (system) volume is less than 30GB or less than 30% | | Not implemented | Not assigned |
| OS002 | Total Size of C: | Total size of C: (system) volume is less than 130GB | | Not implemented | Not assigned |
