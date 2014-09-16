# draft

McWRT is built exactly like stock OpenWRT. For consistency, this documentation is based on a minimal Debian Wheezy install.

First we must install some build dependencies.

``` 
apt-get install git make gcc g++ bzip2 unzip libz-dev gawk python libncurses5-dev
```

The version of subversion in Wheezy too old to work correctly with all of the OpenWrt package feeds so we will install a more recent version from [wheezy-backports] (
http://backports.debian.org/).

```
echo "deb http://ftp.us.debian.org/debian/ wheezy-backports main" | sudo tee -a /etc/apt/sources.list
apt-get update
apt-get -t wheezy-backports install subversion
```

Clone the McWrt repository into our local computer.

```
git clone https://github.com/Chadster766/McWRT.git
```

Change to the proper build directory.

```
cd McWRT/attitude_adjustment/
```

Update package feeds.

```
./update.sh
```

McWRT comes with a configuration file which is known to work with an WRT1900AC so we can skip the configuration step and do straight to the build.

```
make V=s
```

