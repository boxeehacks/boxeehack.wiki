This is just a placeholder for me to put down stuff related to my attempt to compile Boxee.  Keep note this is for attempting build on a 32-bit Ubuntu - if you are running 64-bit Ubuntu use the python2.4-minimal_2.4.6-1ubuntu3.2.9.10.1_amd64.deb which can be found at
<pre># wget http://64.12.96.232/pool/main/p/python2.4/python2.4-minimal_2.4.6-1ubuntu3.2.9.10.1_amd64.deb</pre>

First you'll need to install Ubuntu Desktop (12.10). I've done so using VMWare Fusion (also working on Parallels 12.10 LTS 32 and 64bit versions - preferably LTS for stability - also, use a clean install disk, not the actual 'download from parallels' as this causes the user directories to become virtual and goofing up your paths / making you use '' to avoid this, use a clean disk)

After install is complete, download and extract both the IntelCE SDK and the Boxee 1.5.1 source. It can be found at bbx.boxee.tv . Just log in with your boxee account and you'll find it in the downloads section.

Versions I've been using are:
boxee-sources-1.5.1-b6a5be1.tar.xz (boxee source)
Intel-13.11.232647-dist.tar.bz2 (intelce sdk sources)

From a terminal window do:
<pre>
# sudo apt-get install wget patch flex bison gettext libtool autoconf cmake nasm gperf g++ gawk doxygen swig libsdl-image1.2-dev liblzo2-dev php5-cli libncurses5-dev texinfo
# cd /tmp
# wget http://64.12.96.232/pool/main/p/python2.4/python2.4-minimal_2.4.6-1ubuntu3.2.9.10.1_i386.deb
# sudo dpkg --install python2.4-minimal_2.4.6-1ubuntu3.2.9.10.1_i386.deb
</pre>

Then install the IntelCE SDK by going into wherever you downloaded the intel sdk and then:
<pre>
# cd BASE
# ./installer
# cd ../GPL
# ./installer
</pre>

The configure and install the SDK:
<pre>
# cd ~
# cd IntelCE-13.232647
# make menuconfig
</pre>
accept the default settings once they come up
<pre>
# sudo make
</pre>

This will fail at building the display module. To circumvent edit the file package/display/display.mk and in DISPLAY_DEPS remove hdmi_hdcp .

There are still some things that fail, but not yet sure if essential. Try:
<pre>
# sudo make -k
</pre>

After this is complete you should have the CE4100 SDK installed! (located in your home user directory /home/username/IntelCE-13.232647 or $HOME/IntelCE-13.232647)

Now setup the Boxee side:
<pre>
# sudo mkdir /opt/canmore
# sudo ln -s $HOME/IntelCE-13.232647/build_i686/staging_dir /opt/canmore/IntelCE
# sudo ln -s $HOME/IntelCE-13.232647/build_i686/staging_dir/bin /opt/canmore/toolchains
# sudo ln -s $HOME/IntelCE-13.232647/project_build_i686/IntelCE/root /opt/canmore/targetfs
# sudo ln -s $HOME/IntelCE-13.232647 /opt/canmore/sdk
</pre>

Edit your .bash_profile and add /opt/canmore/toolchains to the PATH. E.g. by adding:
<pre># nano ~/.bash_profile</pre>
E.g. by adding:
<pre>
export PATH=/opt/canmore/toolchains:$PATH
</pre>

Refresh your .bash_profile by issuing:
<pre># . ~/.bash_profile</pre> (if outside your home directory) if you are inside your home directory simply type:
<pre># . .bash_profile</pre> (that is a space between dots)
You should now be able to test whether everything works by running:
<pre>
# i686-cm-linux-gcc
</pre>

The build currently still fails horribly. So maybe we'll have to fix more build errors manually.
(please post any errors that you find) - so far i've found errors in the autoconf files the toolchain uses which has /home/xxx/xxx/xxx/xxx/i686_elf/xxx/xxx.xx instead of my home user - for example, some files should be written with $HOME/path/to/files/needed - instead, the boxee supplied files (not all, but some) have /home/someoen/elses/home/user/path/to/files - after i manually edited those out, the build proceeded...

However, still fails (will keep updating this until all errors are weeded out)

We need to prepare some things for the Boxee build:
<pre>
# cd /opt/canmore/IntelCE/include
# sudo mv config.h config.h.orig
</pre>

Then create the powervr.ini and platform_config.hcfg files:
<pre>
# sudo nano /etc/powervr.ini
</pre>
Fill it with:
<pre>
DisableHWTextureUpload=1
</pre>

Then:
<pre>
# sudo mkdir /etc/platform_config
# sudo mkdir /etc/platform_config/ce4100
# sudo nano /etc/platform_config/ce4100/platform_config.hcfg
</pre>
Fill it with:
<pre>
       media_base_address = 0x28000000  //640M
</pre>

**Links**
https://github.com/Boxee/client-3rdparty - Buildchain for all thirdparty binaries on Boxee Box
https://build.pub.meego.com/package/show?package=xbmc-gles&project=home%3Aarfoll%3Axbmc-testing - XBMC for Meego (which runs on CE4100 hardware, like the Cocom)
http://code.google.com/p/googletv-mirrored-source/source/browse/?repo=v1#hg%2Fintel-sdk - Some other code packages that could help with the issues with the intel sdk?