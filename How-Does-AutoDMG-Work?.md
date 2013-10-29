This page serves to document the inner workings of AutoDMG, and will be expanded as needed.

# Core Script

At the core of AutoDMG is a shell script called [installesdtodmg.sh](https://github.com/MagerValp/AutoDMG/blob/master/AutoDMG/installesdtodmg.sh). If you strip away the sanity checks, error handling, and progress reports, you end up with the equivalent of the following commands:

    # Mount the install media.
    hdiutil attach -noverify -mountpoint /tmp/installesd /Applications/Install\ OS\ X\ Mavericks.app/Contents/SharedSupport/InstallESD.dmg
    # Create a sparse read/write disk image.
    hdiutil create -size 32g -type SPARSE -fs HFS+J -volname "Macintosh HD" -uid 0 -gid 80 -mode 1775 /tmp/output.sparseimage
    # Attach it.
    hdiutil attach -noverify -mountpoint /tmp/os -owners on /tmp/output.sparseimage
    # Install the OS.
    installer -pkg /tmp/installesd/Packages/OSInstall.mpkg -target /tmp/os
    # Detach the images.
    hdiutil detach /tmp/os
    hdiutil detach /tmp/installesd
    # Convert the image to read only.
    hdiutil convert -format UDZO /tmp/output.sparseimage -o output.dmg
    # Scan the image for restore. (Not actually in installesdtodmg.sh!)
    asr imagescan --source /tmp/output.dmg


# Application Design

## Important Classes

TODO

## Helper Processes

TODO

## IPC Protocol

TODO
