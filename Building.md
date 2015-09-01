McWRT is built like stock OpenWRT. For consistency, this documentation is based on a minimal Debian Wheezy install.

First we must install some build dependencies.

``` 
sudo apt-get install build-essential flex gettext git gawk libncurses5-dev make pkg-config python unzip zlib1g-dev
```

The version of subversion in Wheezy is too old to work correctly with all of the OpenWrt package feeds so we will install a more recent version from [wheezy-backports] (
http://backports.debian.org/).

```
sudo echo "deb http://ftp.us.debian.org/debian/ wheezy-backports main" | sudo tee -a /etc/apt/sources.list
sudo apt-get update
sudo apt-get -t wheezy-backports install subversion
```

Clone the McWrt repository into your local computer.

```
git clone https://github.com/Chadster766/McWRT.git
```

Change to the proper build directory.

```
cd McWRT/attitude_adjustment/
```

Extract package feeds.

```
tar -xf feeds.tar
```

Change line 20 of file package/feeds/packages/cyrus-sasl/Makefile
PKG_FIXUP:=autoreconf libtool

```
nano package/feeds/packages/cyrus-sasl/Makefile
```

```
PKG_FIXUP:=autoreconf libtool
```

McWRT comes with a configuration file (.config) which works with an WRT1900AC. To prevent sporadic build failures it works best to refresh the configuration file.

```
make menuconfig
Exit
Save
```  

```
make V=s
```

Finally, to speed the build process you can run parallel build jobs with the 'j' flag. For example

```
make -j8 V=s
```
where '8' is the number of cores on you processor. NOTE! I have experience many random build failures when doing the build with multiple threads. Sometimes the build can be recovered by running "make V=s" other times you must do a 'make distclean' in order to rebuild from the beginning. 

Cleaning your build environment:
-
1.  cd attitude_adjustment/scripts/config
1.  make clean
1.  cd attitude_adjustment/scripts
1.  ./feeds clean
1.  cd attitude_adjustment
1.  make dirclean
1.  make clean
1.  cd attitude_adjustment
1.  ./update.sh
1.  vim attitude_adjustment/package/feeds/packages/cyrus-sasl/Makefile
1.  change line 20 to PKG_FIXUP:=autoreconf libtool
1.  git checkout attitude_adjustment/.config
1.  make V=s