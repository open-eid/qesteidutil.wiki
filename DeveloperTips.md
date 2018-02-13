## Logging
Export PCSC_DEBUG=1 environment variable to see SCard* calls and results.  
Export APDU_DEBUG=1 environment variable to see sent and received APDU-s.  
Default standard out is logged or to file when its found.
- Windows: %TEMP%\qesteidutil.log
- OSX: $TMPDIR/ee.ria.qesteidutil/qesteidutil.log (Sandbox)
- OSX: $TMPDIR/qesteidutil.log (Non sandbox)
- Linux: $TEMP/qesteidutil.log

## Disable PinPad support
Export SMARTCARDPP_NOPINPAD=1 environment variable.

## Building
### Building in sandboxed environment.
Comment out lines  
https://github.com/open-eid/qdigidoc/blob/master/client/CMakeLists.txt#L3-L10  
Replace line  
https://github.com/open-eid/qdigidoc/blob/master/client/CMakeLists.txt#L17   
`qt5_add_resources( SOURCES images/images.qrc ${CMAKE_CURRENT_BINARY_DIR}/tr.qrc ${CMAKE_CURRENT_BINARY_DIR}/TSL.qrc )`  
with   
`qt5_add_resources( SOURCES images/images.qrc ${CMAKE_CURRENT_BINARY_DIR}/tr.qrc TSL.qrc )`

Download latest Config files to qdigidoc/common
- https://id.eesti.ee/config.json
- https://id.eesti.ee/config.rsa
- https://id.eesti.ee/config.pub

## Configuration parameters
Detailed description of fallback paths and rules
- http://doc.qt.io/qt-5/qsettings.html#platform-specific-notes
- http://doc.qt.io/qt-5/qsettings.html#fallback-mechanism

### General
- Language - Application language
- LastCheck - Version check
- LastCheckWarning - Version check
- showRegCert - Windows: Asks confirmation to add certificates to MS Cert Store on startup
- PROXY-HOST - Proxy hostname and port used for Certificate update process "localhost:3128"
- PROXY-USER - Proxy username used for Certificate update process
- PROXY-PASS - Proxy password used for Certificate update process
- disableSave - Disables save file dialogs

### Windows
- [HKEY_CURRENT_USER\Software\Estonian ID Card\qesteidutil]
- [HKEY_CURRENT_USER\Software\Estonian ID Card\OrganizationDefaults\Main]
- [HKEY_CURRENT_USER\Software\Estonian ID Card\OrganizationDefaults\Utility]

### OSX
- defaults read ee.ria.qesteidutil
- ~/Library/Containers/ee.ria.qesteidutil/Data/Library/Preferences/ee.ria.qesteidutil.plist
- ~/Library/Preferences/ee.ria.qesteidutil.plist

### Linux
- ~/.config/Estonian ID Card/qesteidutil.conf 
- ~/.config/Estonian ID Card.conf