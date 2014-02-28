This page documents build instructions for various platforms.  It is assumed the code is checked out and gcc is installed.

Centos/RHEL 6.4 and 6.5
-----------------------

The EPEL repo is required for dependency retrieval through yum.

```
sudo yum install ldns-devel libidn-devel unbound-devel
./configure
make
sudo make install
```

Ubuntu 12.x and 13.x
--------------------

```
sudo apt-get install libunbound-dev libldns-dev libidn11-dev
./configure
make
sudo make install
```

OSX
---

We recommend building and installing via [Homebrew](http://brew.sh/) via `brew install getdns`.


