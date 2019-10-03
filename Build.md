# How to Build

Open a terminal and navigate to the top level directory of the repo.

Here you will find a file named oe-init-build-env

Source the file with the following command

source oe-init-build-env

You can now build the image using BitBake like so

bitbake core-image-base

Once the build is complete the resulting image can be found in

/build/tmp/deploy/images/

