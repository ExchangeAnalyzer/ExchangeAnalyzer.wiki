# Build Numbers

Check if Exchange Servers are running the latest build. This test uses Exchange Server build number info stored in an XML file. When Microsoft releases a new version of Exchange (such as a cumulative update) the XML data may become out of date, in which case you should update your XML file by downloading the latest build of Exchange Analyzer (we'll do our best to push an update when Microsoft releases new builds).

Alternatively, You can manually check your server build numbers using the links below.

## Best Practice

Maintaining your Exchange Servers with the latest updates is a best practice. Staying up to date with the new builds of any software product is generally a good idea, because it means you’re receiving the latest bug fixes, security updates, and feature compatibility with any integrated components.

- [Exchange Best Practices: Keeping Servers Updated](http://exchangeserverpro.com/exchange-best-practices-keeping-servers-updates/)

## What To Do

Update your Exchange servers to a supported build, and implement a regular change cycle to maintain the servers with future updates.
- [Servicing Exchange 2013](http://blogs.technet.com/b/exchange/archive/2013/02/08/servicing-exchange-2013.aspx)
- [Exchange Server Updates: build numbers and release dates](https://technet.microsoft.com/en-us/library/hh135098(v=exchg.150).aspx)

For Edge Transport servers, the report may be a false-positive due to EdgeSync not updating Active Directory with the new build number when an Edge server is upgraded. To correct this, recreate the Edge Subscription so that Active Directory is updated with the actual build number of the Edge Transport server.

## Exceptions

Some applications and third party integrations may not be supported on the latest version of Exchange. In such cases, you may need to wait short period of time for those products to make a supportability statement before you update. However, if other applications are causing you to run unsupported versions of Exchange, then you should reconsider your use of those products.