# Switching libpgplot-perl from giza to pgplot5

As of 1:2.21-7 the package switched from pgplot5 to giza, but this did break Veloce Acquire software for the instrument at Anglo Australian Telescope; content was rendered improperly, and the window would not stay on display.

Others may have similar problems on Debian or Ubuntu.  Here's a fix that involves rebuilding the package.  Please also contribute to Debian bugs for the package.

## 1. Add source packages to source list

* add `deb-src` entries to your `/etc/apt/sources.list`,
* update the package lists with `sudo apt update`,

## 2. Install build dependencies

* use `apt build-dep libpgplot-perl` to install build dependencies,

## 3. Install packages

```
sudo apt install git dpkg-dev pgplot5 chrpath
```

This will also remove _giza-dev_.

## 4. Clone the repository

```
git clone https://github.com/sso-aat/libpgplot-perl.git
cd libpgplot-perl
```

## 5. Build the package for local use

```
dpkg-buildpackage -b -us -uc
```

The `-b` builds a binary package.  The `-us -uc` avoids signing.

## 6. Install the package

```
sudo dpkg -i ../libpgplot-perl_2.28-1anu0_amd64.deb
```

## 7. Hold the package

```
sudo apt-mark hold libpgplot-perl
```

This is so that it won't be updated by unattended upgrades.

# References

* [Debian Bug #869135](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=869135)
