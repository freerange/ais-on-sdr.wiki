This walks through the creation of an Ubuntu VM running in VirtualBox on a Mac OS X Yosemite host.

1. Download the [64bit Ubuntu 14.04 image from osboxes.org](http://www.osboxes.org/ubuntu/).

2. Install [p7zip](http://p7zip.sourceforge.net/) using Homebrew.

        $ brew install p7zip

3. Unzip the downloaded .vdi hard disk image.

        $ 7z e Ubuntu_14.04.2-64bit.7z

4. Create a new Ubuntu virtual machine in VirtualBox.

__NOTE.__ Ensure you add the .vdi hard disk you've just expanded.

5. Install VirtualBox Guest Additions
