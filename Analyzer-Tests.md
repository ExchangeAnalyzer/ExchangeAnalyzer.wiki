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
