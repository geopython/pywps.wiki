# Source Code

# Documentation

# Communications

# Debian Packaging

```bash

# you need the following packages to be able to build a .deb package
sudo apt-get install devscripts debhelper python-setuptools
# for a new debian release follow these steps:
# Update `/debian/changelog`
cd debian
dch
cd ..
# build binary package (from ``pywps`` root directory)
debuild -b -uc -us
```

## Note On Licensing

The license in ``debian/copyright`` appears as **Expat** because according to [Debian packaging manual](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/#license-specification) that's the flavour of the MIT license that **pywps** uses.