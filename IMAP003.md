# IMAP Protocol Logging

Checks that protocol logging is not enabled for IMAP.

## Best Practice

Protocol logging for IMAP should be enabled only on a temporary basis for troubleshooting, and not left permanently enabled. IMAP protocol logging has no log age/retention settings to prevent unlimited growth of the log files, which can result in the files consuming all available free disk space over time.

- [Don’t Leave IMAP/IMAP Protocol Logging Enabled](http://exchangeserverpro.com/dont-leave-IMAPimap-protocol-logging-enabled/)

## What To Do

Disable protocol logging for IMAP on your Exchange servers.

## Exceptions

If you require IMAP protocol logging to be turned on permanently, implement a separate process that will automatically compress, archive, or remove older log files to reclaim disk space on the server.