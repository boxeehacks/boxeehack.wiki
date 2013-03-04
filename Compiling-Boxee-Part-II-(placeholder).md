Now that I have more free time on my hands, I am attempting at this moment to build on a fresh copy of Ubuntu 12.04.2LTS (64)

1. Downloaded and unpackaged both source archives from **bbx.boxee.tv** (login required):
<pre>
**boxee-sources-1.5.1-b6a5be1.tar.xz (Boxee sources)**
**Intel-13.11.232647-dist.tar.bz2 (IntelCE SDK sources)**
</pre>

2. Installed some required packages into Ubuntu:
<pre>
sudo apt-get install wget patch flex bison gettext libtool autoconf cmake nasm gperf g++ gawk doxygen swig liblzo2-dev php5-cli make g++ gcc gawk pmount nasm automake cmake bison libsdl1.2-dev libfribidi-dev liblzo2-dev libfreetype6-dev libsqlite3-dev libogg-dev libasound2-dev python-sqlite libglew1.5-dev libcurl4-openssl-dev libmad0-dev libogg-dev libvorbis-dev libsmbclient-dev libmysqlclient-dev libpcre3-dev libdbus-1-dev libjasper-dev libfontconfig1-dev libbz2-dev libboost-dev libfaac-dev libenca-dev libpng12-dev libjpeg62-dev libcdio-dev libsamplerate0-dev libmms-dev libmpeg3-dev libfaad-dev libflac-dev doxygen php5 swig libssl-dev libgdbm-dev libvdpau-dev libxmu-dev libxtst-dev libxinerama-dev libhal-dev libhal-storage-dev gperf libtool gettext libtool yasm cmake jasper openssl sqlite3 doxygen
</pre>

3. Installed the "suggested" packages as well (mostly docs):
<pre>
sudo apt-get install apache2-doc apache2-suexec aptitude-doc-en debtags autoconf2.13 autoconf-archive gnu-standards autoconf-doc bison-doc busybox docbook docbook-dsssl docbook-defguide docbook-xsl-doc-html docbook-xsl-doc-pdf docbook-xsl-doc-text libsaxon-java libxalan2-java libxslthl-java docbook-xsl-saxon fop xalan dbtoepub doxygen-doc doxygen-gui graphviz opencryptoki build-essential g++-multilib g++-4.6-multilib gcc-4.6-doc libstdc++6-4.6-dbg gettext-doc libterm-readline-gnu-perl libterm-readline-perl-perl djvulibre-bin finger krb5-doc auctex php-pear libasound2-doc libboost1.46-doc libboost-date-time1.46-dev libboost-filesystem1.46-dev libboost-graph1.46-dev libboost-iostreams1.46-dev libboost-math1.46-dev libboost-program-options1.46-dev libboost-python1.46-dev libboost-random1.46-dev libboost-regex1.46-dev libboost-serialization1.46-dev libboost-signals1.46-dev libboost-system1.46-dev libboost-test1.46-dev libboost-thread1.46-dev libboost-wave1.46-dev xsltproc default-jdk libcurl3-dbg libcwidget-dev libgcrypt11-doc glew-utils1.5 libglib2.0-doc gnutls-doc gnutls-bin krb5-user hal-doc libdata-dump-perl hspell libtool-doc libcrypt-ssleay-perl ncurses-doc libhtml-template-perl libxml-simple-perl libqca2-plugin-cyrus-sasl libqca2-plugin-gnupg libqca2-plugin-ossl sqlite3-doc libstdc++6-4.6-doc gfortran libvdpau-doc libauthen-ntlm-perl libxcb-doc phonon-backend-vlc gstreamer0.10-plugins-ugly php5-suhosin libmail-box-perl python-qt4-dbg python-sqlite-dbg opensp swig-doc swig-examples swig2.0-examples swig2.0-doc debhelper perl-tk dvidvi fragmaster latexmk purifyeps xindy psutils t1utils texpower dot2tex
</pre>
Even more suggested packages:
<pre>
sudo apt-get install catdvi dvipng clisp-doc clisp-dev slime dh-make tagcoll djvulibre-desktop psgml jadetex docbook-dsssl-doc debian-keyring emacs23-el fop-doc libservlet2.5-java lib32stdc++6-4.6-dbg lib32mudflap0 gfortran-multilib gfortran-doc gfortran-4.6-multilib gfortran-4.6-doc libgfortran3-dbg graphviz-doc devhelp equivs gs-common libavalon-framework-java-doc libbackport-util-concurrent-java-doc libbluray-bdj python3 bsh libcommons-io-java-doc libcommons-logging-java-doc libexcalibur-logkit-java libc-dbg libcwidget-doc libdom4j-java-doc graphicsmagick-dbg libipc-sharedcache-perl icu-doc libjaxme-java-doc libjaxp1.3-java-gcj java-virtual-machine libjdom1-java-doc libjline-java-doc liblog4j1.2-java-doc libgnumail-java libmx4j-java m17n-docs libmagickcore4-extra libmail-imapclient-perl libmime-tools-perl spamassassin libsaxon-java-doc libsaxonb-java-doc sidplay-base xsidplay libsigc++-2.0-doc libxalan2-java-doc libxsltc-java libxerces2-java-doc libxerces2-java-gcj libxml-commons-resolver1.1-java-doc libxom-java-doc openjdk-6-demo openjdk-6-source visualvm icedtea-plugin fonts-ipafont-gothic fonts-ipafont-mincho ttf-telugu-fonts ttf-oriya-fonts ttf-kannada-fonts ttf-bengali-fonts xfig ivtools-bin tgif transfig python-gdbm-dbg python-tk-dbg librhino-java-doc ri ruby-dev ruby1.8-examples ri1.8 texpower-examples videolan-doc blt-demo bsh-doc sbcl darcs fastjar gcj-4.6-jdk libgcj12-awt gcj-jdk libjpeg-progs javahelp2-doc libgtk2.0-doc libbcel-java-doc pulseaudio-esound-compat libfelix-framework-java-doc libfelix-main-java-doc libgcj12-dbg libgnumail-java-doc libjna-java-doc libauthen-sasl-perl libjetty-java libhessian-java libqt3-mt-psql libqt3-mt-mysql libswing-layout-java-doc debiandoc-sgml linuxdoc-sgml w3c-dtd-xhtml w3-dtd-mathml tix python-uniconvertor-dbg python3-doc python3-tk python3.2-doc binfmt-support razor libnet-ident-perl libdbi-perl pyzor libmail-dkim-perl tclreadline x-ttcidfont-conf gimp xfig-doc gsfonts-x11 spell psfontmgr libfont-freetype-perl ant gcj-4.6-source gimp-data-extras libgssapi-perl libgcj-doc libhessian-java-doc jetty libjetty-java-doc sgmls-doc groff linuxdoc-tools-text linuxdoc-tools-latex linuxdoc-tools-info procmail postfix-mysql postfix-pgsql postfix-ldap postfix-pcre sasl2-bin dovecot-common postfix-cdb postfix-doc python3-examples python3-tk-dbg sbcl-doc sbcl-source texinfo-doc-nonfree texlive-doc-en docbook-mathml default-mta java-gcj-compat ant-gcj ant-doc liboro-java junit jython antlr libjdepend-java libcommons-net-java libjsch-java javacc ant-optional-gcj dovecot-gssapi dovecot-sieve dovecot-pgsql dovecot-mysql dovecot-sqlite dovecot-ldap dovecot-managesieved ntp dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-solr imagemagick-doc autotrace enscript ffmpeg gnuplot grads hp2xx html2ps libwmf-bin mplayer radiance ufraw-batch libjetty-extra-java libjetty-extra antlr3-gcj gnuplot-doc weblint-perl xhtml2ps javacc-doc junit-doc jython-doc libmysql-java libpg-java libcommons-collections3-java-doc libgeronimo-jta-1.0.1b-spec-java geotiff-bin gdal-bin libgeotiff-epsg libhdf4-doc libhdf4-dev hdf4-tools proj-bin libreadline-java-doc tomcat6 libgnomeprintui2.2-0 mplayer-doc fping ntp-doc radiance-doc ufraw python-gdal libhdf4-alt-dev libmyodbc odbc-postgresql tdsodbc unixodbc-bin ogdi-bin tomcat6-docs tomcat6-admin tomcat6-examples tomcat6-user libtcnative-1 gimp-ufraw netcdf-bin netcdf-doc python-numpy-doc python-numpy-dbg python-nose javascript-common python-coverage python-nose-doc libjs-jquery-tablesorter mysql-client postgresql-client postgresql-9.1 postgresql-doc-9.1 oidentd
</pre>

4. Ran **install** scripts from both **BASE** and **GPL** from inside the unpackaged **Intel-13.11.232647-dist.tar.bz2 (IntelCE SDK sources)** directory, which created folder **IntelCE-13.232647** located at /home/yourusername/IntelCE-13.232647

5. Ran
<pre>
make menuconfig
</pre>
Selected defaults

6. Ran
<pre>
sudo make
</pre>
Which returns a few errors which can be resolved by the following:
<pre>
make source-check
</pre>
This will check for all sources, this will fail as an external link it uses has changed since... so now we will use:
<pre>
make source
</pre>
This downloads all sources needed into the **dl** folder
<pre>
make source-check
</pre>
Success!

7. Ran
<pre>
make external-deps
</pre>
Which fails... to resolve edit the file **toolchain/wget-show-external-deps.sh** from:
<pre>
exec basename ${!#}
</pre>
to:
<pre>
exec basename "${!#}"
</pre>
Now run:
<pre>
make external-deps
</pre>
Success! (returns empty, if it returned errors, then that means that is what is missing in dependencies)

8. Now run:
<pre>
sudo make
</pre>
Still returns errors... apparently the string used in the **make menuconfig** section of **U-Boot** which shows **$(BOARD_NAME)** for the UBoot Board name, change this string to **=$(BOARD_NAME)** - also the name of the board should be **ce4100**
Rerun:
<pre>
sudo make
</pre>
More errors.... to resolve the conflicts in dependencies that Boxee/Intel haven't included in these "open source" files... edit the following files: edl.mk, smd_sample_apps.mk, audio.mk, sec.mk, display.mk (located in packages directory) and remove these calls of DEPS+= 
<pre>
hdmi_hdcp - display.mk
audio_fw - audio.mk
flash_appdata - sec.mk
audio_fw - smd_sample_apps.mk
flash_appdata - edl.mk
</pre>

9.  Once all those deps are removed from the package files you can now safely (almost) run:
<pre>
sudo make
</pre>
Which returns finally last error **as and ld too old - version 2.22, bad** but this IntelCE toolchain is only looking for versions 2.17-2.19 - which are located within the toolchain, however, it's still calling what is installed on Ubuntu 2.22 (latest version)

10.