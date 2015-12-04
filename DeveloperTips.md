## Logging
See https://github.com/open-eid/smartcardpp/wiki

## Configuration parameters
Detailed description of fallback paths and rules
- http://doc.qt.io/qt-5/qsettings.html#platform-specific-notes
- http://doc.qt.io/qt-5/qsettings.html#fallback-mechanism

### General
- Language - Application language
- LastCheck - Version check
- LastCheckWarning - Version check
- showRegCert - Windows: Asks confirmation to add certificates to MS Cert Store on startup

### Windows
- [HKEY_CURRENT_USER\Software\Estonian ID Card\qesteidutil]
- [HKEY_CURRENT_USER\Software\Estonian ID Card\OrganizationDefaults\Main]
- [HKEY_CURRENT_USER\Software\Estonian ID Card\OrganizationDefaults\Utility]

### OSX
- defaults read ee.ria.qesteidutil
- ~/Library/Containers/ee.ria.qesteidutil/Data/Library/Preferences/ee.ria.qesteidutil.plist
- ~/Library/Preferences/ee.ria.qesteidutil.plist

### Linux
- ~/.config/Estonian\ ID\ Card/qesteidutil.conf 
- ~/.config/Estonian\ ID\ Card.conf