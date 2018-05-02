_Details on Crypt's preferences_

### Introduction

Crypt stores its configuration info in the `com.grahamgilbert.crypt` preferences domain. By default, this info is stored in `/Library/Preferences/com.grahamgilbert.crypt.plist`, but you can also use MCX, configuration profiles, or `/private/var/root/Library/Preferences/com.grahamgilbert.crypt`, or a combination of these locations with the normal defaults precedence:

- MCX/Configuration profiles
- /private/var/root/Library/Preferences/com.grahamgilbert.crypt.plist
- /Library/Preferences/com.grahamgilbert.crypt.plist

### Details


#### Supported Preference Keys

_(Scroll the table horizontally to see all columns -- GitHub's default view tends to hide the last column, which contains a description of the key.)_

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|
| AppleSoftwareUpdatesOnly | boolean | false | If true, only install updates from an Apple Software Update server. No Munki repository is needed or used.|


ServerURL


### Editing Preferences

DO NOT use a text editor or plist editor to edit preferences located at `/Library/Preferences/com.grahamgilbert.crypt.plist` or the equivalent files in `/var/root/Library/Preferences`.  Editing macOS preferences in this way are likely to lead to unexpected or unwanted results, as your changes may be ignored by macOS's preference caching. Instead, if you must manually change the values of one or more Munki preference, use the `/usr/bin/defaults` command. This is not unique to Munki -- the same recommendations apply to changing any macOS preference.

If you script the setting of Crypt preferences, do not use `PlistBuddy` or any tool designed to manipulate plists, for the same reasons as above. Instead, use the `/usr/bin/defaults` tool or call the CFPreferences methods in CoreFoundation. (https://developer.apple.com/documentation/corefoundation/preferences_utilities?language=objc)

The other supported way to set and manage Crypt's preferences is to use configuration profiles. An example configuration profile can be found here. 

#### Using the `/usr/bin/defaults` command

If you use the `/usr/bin/defaults` command to set values for keys in `com.grahamgilbert.crypt.plist`, remember that values default to the `string` type. If you are writing a boolean, integer, or array value, be sure to add the appropriate type flag. For example:

`defaults write /Library/Preferences/com.grahamgilbert.crypt RemovePlist -bool false`

See `man defaults` for a complete list of type flags.