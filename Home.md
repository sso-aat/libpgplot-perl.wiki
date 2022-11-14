# Switching libpgplot-perl from giza to pgplot5

As of 1:2.21-7 the package switched from pgplot5 to giza, but this did break Veloce Acquire software for the instrument at Anglo Australian Telescope; content was rendered improperly, and the window would not stay on display.

Others may have similar problems on Debian or Ubuntu.  Here's a fix that involves rebuilding the package.  Please also contribute to Debian bugs for the package.

## Add source packages to source list

* add `deb-src` entries to your `/etc/apt/sources.list`,
* update the package lists with `sudo apt update`,

## Install build dependencies

```
apt build-dep libpgplot-perl
```

This installs build dependencies for the existing package, including _giza-dev_.

## Install packages

```
sudo apt install git dpkg-dev pgplot5 chrpath
```

This will also remove _giza-dev_.

## Clone the repository

```
git clone https://github.com/sso-aat/libpgplot-perl.git
cd libpgplot-perl
```

## Check build dependencies

```
dpkg-checkbuilddeps
```

On some systems, this will show an error for unmet dependencies.  Install these by hand, or use `mk-build-deps -i` from the _devscripts_ package.

## Build the package for local use

```
dpkg-buildpackage -b -us -uc
```

The `-b` builds a binary package.  The `-us -uc` avoids signing.

## Install the package

```
sudo dpkg -i ../libpgplot-perl_2.28-1anu0_amd64.deb
```

## Hold the package

```
sudo apt-mark hold libpgplot-perl
```

This is so that it won't be updated by unattended upgrades.

# References

* [Debian Bug #869135](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=869135) package maintainer of Giza suggests switching to Giza,
* [Debian Bug #1023795](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1023795) upstream notes continuing increased impact.
