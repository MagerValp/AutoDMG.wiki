# Introduction

AutoDMG is a tool that lets you create OS X images for deployment, born out of the need to replace [InstaDMG](http://code.google.com/p/instadmg/). Just like InstaDMG it creates never booted [asr](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/asr.8.html) images, helps you apply the latest software updates from Apple, and can be customized further with your own packages.

# Requirements

AutoDMG's requirements are:

* OS X 10.8 Mountain Lion or OS X 10.9 Mavericks.
* An OS X installer from the App Store, e.g. "Install OS X Mavericks.app".
* Additional packages need to be [suitable for deployment](Packages Suitable for Deployment).

# Limitations

It's important to know that while it's in theory possible to include any software package in an image, in practice few packages work if you do, and no effort will be made to support packages with special needs. Out of all the ways you can install packages, including them in an image is the least forgiving, therefore: **less is more**. You should only include the additional packages you absolutely need to have in the image, e.g. your [admin account](http://magervalp.github.io/CreateUserPkg/) and [management agent](http://code.google.com/p/munki/), no more. If at all possible, install packages in a DeployStudio workflow or with your management agent instead.

# Building an Image

1) Launch AutoDMG and drag and drop an installer onto the source box.

![gettingstarted-01](https://f.cloud.github.com/assets/404393/1424973/b334f7da-402a-11e3-8d5d-956d619fb885.png)

2) AutoDMG will offer updates to apply. If they aren't already cached you can click the button to download them.

![gettingstarted-02](https://f.cloud.github.com/assets/404393/1424975/b35de4b0-402a-11e3-8e51-d3bdf05a8f6c.png)

3) Add any additional packages you want to include in the image.

![gettingstarted-03](https://f.cloud.github.com/assets/404393/1424976/b35e975c-402a-11e3-8c86-41f4dd1c0f69.png)

4) Click Build.

![gettingstarted-04](https://f.cloud.github.com/assets/404393/1424977/b35eb426-402a-11e3-8c7c-422d2a606e84.png)

5) AutoDMG will suggest a name for your image based on the current date and OS that you're installing. It also includes the correct file extension (.hfs.dmg) for DeployStudio.

![gettingstarted-05](https://f.cloud.github.com/assets/404393/1424979/b35fcfaa-402a-11e3-893e-b00d680eab5b.png)

6) Authenticate with an admin account to start the build.

![gettingstarted-06](https://f.cloud.github.com/assets/404393/1424978/b35f40bc-402a-11e3-939e-e5c810cfbb10.png)

7) AutoDMG will create a disk image, install OS X, and the additional packages. Even on a fast machine this takes at least 10-15 minutes.

![gettingstarted-07](https://f.cloud.github.com/assets/404393/1424974/b34c3328-402a-11e3-8097-b6e65f65886a.png)

8) When the image is done, click Reveal to open it in the Finder.

![gettingstarted-08](https://f.cloud.github.com/assets/404393/1424980/b363a170-402a-11e3-8a61-633a12a5f349.png)

9) The image is now ready for deployment.

![gettingstarted-09](https://f.cloud.github.com/assets/404393/2471614/c864830a-b028-11e3-9ad2-a832a308c8f0.png)

## If Building Fails

Should anything go wrong, open the log window and look for clues. If you create a [bug report](https://github.com/MagerValp/AutoDMG/issues), please save the log and copy a link to it in the report.

![gettingstarted-log](https://f.cloud.github.com/assets/404393/1424981/b3745196-402a-11e3-9b2e-4d52eb240a71.png)
