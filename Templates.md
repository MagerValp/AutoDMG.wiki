Templates are used to save and load the current build configuration.

Template files can also be used on the [command line](command-line-interface) and allows you to specify several advanced options to be used when building an image. The expected file extension is .adtmpl, but since they're actually [property lists](http://en.wikipedia.org/wiki/Property_list) .plist is also allowed.

# Options

## `TemplateFormat` (string)

Currently `1.0`.

## `SourcePath` (string)

The path to an OS X installer or InstallESD image.

## `OutputPath` (string)

Path to where the dmg should be created.

## `VolumeName` (string, default="Macintosh HD")

Specify system volume name.

## `VolumeSize` (integer, default=automatic)

Specify system volume size, in GB.

## `ApplyUpdates` (boolean, default=no)

True means include packages from the update profile (only available if building with the latest point release).

## `AdditionalPackages` (array of strings)

Paths to additional packages to include when building.

## `IncludeTemplates` (array of strings)

Paths to templates that will be included, allowing you to nest templates e.g. to share a common set of base packages. Templates are included in order, and later inclusions override options in previously included templates, while the parent template overrides options in its children. Additional packages are appended to the list, while other options are overridden.

When a template file includes both IncludeTemplates and AdditionalPackages keys, the items within the IncludeTemplates will be installed first, followed by the AdditionalPackages.

# Sample Template

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
    	<key>TemplateFormat</key>
    	<string>1.0</string>
    	<key>SourcePath</key>
    	<string>/Users/Shared/Sources/Install OS X Mavericks 10.9.2 13C64/Install OS X Mavericks.app</string>
    	<key>OutputPath</key>
    	<string>/Users/Shared/BaseImage-10.9.2-13C64.dmg</string>
    	<key>VolumeName</key>
    	<string>Macintosh HD</string>
    	<key>ApplyUpdates</key>
    	<true/>
    	<key>AdditionalPackages</key>
    	<array>
    		<string>/Users/Shared/CustomPackages/AppleSetupDone.pkg</string>
    		<string>/Users/Shared/CustomPackages/Absolute Manage LoginWindow/AMLoginWindow-1.7-20131004.pkg</string>
    	</array>
    	<key>IncludeTemplates</key>
    	<array>
    		<string>BaseSoftware.adtmpl</string>
    	</array>
    </dict>
    </plist>
