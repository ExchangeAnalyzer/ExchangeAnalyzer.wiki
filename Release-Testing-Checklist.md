Ideally these tests will be performed during the development of each Exchange Analyzer test, improving the chances of release testing being successful.

In each test environment perform the following tests:

- Run from Exchange Management Shell on:
  - Exchange 2016 server
  - Exchange 2013 server
- Run from PS Remoting session:
  - Connected to an Exchange 2016 server
  - Connected to an Exchange 2013 server

For each of the above, run Exchange Analyzer with and without verbose output. Look for:
- unexpected errors or warnings thrown when no verbose output is used
- tests that provide no, or very little verbose output
- verbose output that is unclear as to its meaning