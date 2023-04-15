As MobileMe's services evolved over the years, its daemons evolved alongside. The following information is regarding its final incarnation in OS X 10.7.

Many components are involved:
 - The preference pane utilizes executables such as `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/OSServices.framework/Versions/A/Support/CSConfigDotMacCert`. This binary is used to request certificates for iChat and other sharing-related functionality.
 - `/System/Library/PrivateFrameworks/DotMacSyncManager.framework/Versions/A/Resources/mobilemesyncclient` is leveraged for syncing actual data.

## Useful Defaults
 - The key `com.apple.DotMacKit.LoggingLevel` can be set in any domain - for example, the global domain.
   - When set to string `DMDebugLogging`, a lot of useful information regarding requests is logged.
   - This is checked within ISSupport.framework.
 - The key `LoggingLevel` in `com.apple.DotMacSync`:
   - It can be set to several strings:
     - `error` (default)
     - `warn`
     - `info`
     - `debug`
     - `verbose`
   - This is via `DotMacSyncManager.framework`.