### 1. Q: Can I build images for one OS while running another?

A: No. Apple's installer does not work across OS versions. If you want to build a 10.9 image, AutoDMG needs to run on a 10.9 machine.

### 2. Q: Can I build with an old point release and apply the combo update?

A: You can, but I strongly recommend against it, and AutoDMG will never offer the combo as an update. Download the latest installer from the App Store and use that as the source.

### 3. Q: How do I create a recovery partition?

A: It's already included in the output image. If you're using DeployStudio just add the image to Masters/HFS, there's no need for a separate recovery dmg.

### 4. Q: How do I avoid including a recovery partition?

A: Apple's installer automatically creates the recovery partition as part of the installation, and there's no option to turn it off. If you really want to you can modify installesdtodmg.sh to create a non-journaled HFS+ sparseimage, which as a side effect causes the recovery partition installation to fail.