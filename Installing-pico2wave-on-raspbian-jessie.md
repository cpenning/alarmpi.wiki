Hopefully this page will be out of date soon, but as of 3/13/2016 you can't simply do this (go ahead and try it anyway, it might just work:)

    sudo apt-get install libttspico-utils

If that didn't work, you'll need to build it yourself. Don't worry, it's easy. I thieved most of these instructions from [here](http://rpihome.blogspot.com/2015/02/installing-pico-tts.html). But that was written for wheezy and I found that it was a little trickier with jessie. Here we go:

First of all you need to open the file /etc/apt/sources.list and check it contains (the last line should be uncommented) the following lines:

    deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi
    # Uncomment line below then 'apt-get update' to enable 'apt-get source'
    deb-src http://archive.raspbian.org/raspbian/ jessie main contrib non-free rpi

Then as it says in the comment, do:

    sudo apt-get update

Now, in the alarmpi project we are instructed to make a ramdrive and mount it on /mnt/ram -- I do a lot of my work here because it saves the SD card some wear and tear. This assumes that is already in place -- note that this should be mounted **without** the noexec option. Modify as you wish.

    mkdir -p /mnt/ram/pico_build
    cd /mnt/ram/pico_build
    apt-get source libttspico-utils
    cd svox-1.0+git*

In your favorite editer, modify the file debian/control such that it no longer specifies the automake version. That is change the line that looks like this:

    Build-Depends: debhelper (>= 9~), automake1.11, autoconf, libtool, help2man, libpopt-dev, hardening-wrapper

So that it looks like this:

    Build-Depends: debhelper (>= 9~), automake, autoconf, libtool, help2man, libpopt-dev, hardening-wrapper

And save it. Then you can do this:

    sudo dpkg-buildpackage -rfakeroot -us -uc
    cd ..
    sudo dpkg -i libttspico-data_*
    sudo dpkg -i libttspico0_*
    sudo dpkg -i libttspico-utils_*

That should be it. Note that if you get a permission denied error, your /mnt/ram was mounted with the noexec option set in fstab. Build somewhere else.

You can test your install like this:

    pico2wave -w test.wav "it works! "
    aplay test.wav

Cheers!