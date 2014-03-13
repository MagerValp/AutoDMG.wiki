As of version 1.3 AutoDMG has a command-line interface. It's targeted at users who wish to automate builds and exposes some advanced functionality that isn't (yet?) available in the GUI.

# Starting AutoDMG in CLI mode

You can start AutoDMG by executing the binary inside the app bundle and giving it an argument (without arguments the GUI launches). For example `-h` will show you the usage:

    termos:~ user$ /Applications/AutoDMG.app/Contents/MacOS/AutoDMG -h
    usage: AutoDMG [-h] [-v] [-L LEVEL] [-l LOGFILE]
                   {build,download,list,update} ...
    [...]


# Subcommands

You can run each subcommand with `-h` to see what arguments are supported.


## `build`

The build command is used to build images. It expects either an OS X installer as the first argument, or a [template](Templates) file.

When a [template](Templates) is used command-line arguments can be used to override options specified in the template.


## `list`

List the available software updates from Apple given a version and build such as `10.9.2 13C64`.


## `download`

Download missing software updates to the cache, expects a version and build just like list.


## `update`

Download the latest list of software updates.
