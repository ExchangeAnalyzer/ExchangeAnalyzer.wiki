# Pagefile min and max sizes

Check to make sure that the Pagefile Initial and Maximum values are the same.

## Best Practice

"Setting the paging file's initial size and maximum size to the same value increases efficiency because the operating system does not need to expand the file during processing. Setting different values for initial and maximum size can contribute to disk fragmentation."

## What To Do

Set the Pagefile initial and maximum values to RAM + 10 MB.

## References
https://technet.microsoft.com/en-us/library/cc938592.aspx

## Exceptions