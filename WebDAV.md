Much of MobileMe's functionality relies on WebDAV - for example, iDisk, or sync as a whole.

There appear to be many instances where Apple added their own extensions to the protocol.

## Custom WebDAV Methods
Custom WebDAV methods are all prefixed with `DM`. The header `X-Webdav-Method` is included when utilizing non-standard methods, and its HTTP method is instead set to `POST`.

 - `DMMKPATH`
 - `DMOVERLAY`
 - `DMUNZIP`
 - `DMMKPATHS`
 - `DMPATCHPATHS`