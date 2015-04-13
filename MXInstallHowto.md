# Introduction #

This is short instruction howto install MX on debian based OS.
Starting point: clean minimal installation of debian.

# Details #

All .deb files used below can be found here: http://code.google.com/p/azouk-libraries/downloads/list?&q=MX+reqs

Run the following commands:
```
openbci:~# cat /etc/apt/sources.list
deb http://ftp.de.debian.org/debian lenny main contrib non-free
deb http://ftp.de.debian.org/debian-volatile lenny/volatile main contrib non-free
deb http://ftp.de.debian.org/debian-security lenny/updates main contrib non-free
openbci:~# apt-get update
openbci:~# apt-get dist-upgrade
openbci:~# apt-get install g++ subversion
openbci:~# apt-get install libboost-signals1.35*
openbci:~# set -e; mkdir /tmp/mx-server-rqs && cd /tmp/mx-server-rqs
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/protobuf-compiler_2.1.0-1_i386.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/libprotobuf4_2.1.0-1_i386.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/libprotobuf-dev_2.1.0-1_i386.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/python-protobuf_2.1.0-1_all.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/libprotoc-dev_2.1.0-1_i386.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/protobuf/libprotoc4_2.1.0-1_i386.deb
openbci:/tmp/mx-server-rqs# wget http://ftp.hr.debian.org/debian/pool/main/p/python-support/python-support_1.0.4_all.deb
openbci:/tmp/mx-server-rqs# dpkg -i *.deb
openbci:/tmp/mx-server-rqs# cd
openbci:~# svn checkout http://azouk-libraries.googlecode.com/svn/trunk/ azouk-libraries
openbci:~# cd azouk-libraries/src
openbci:~/azouk-libraries/src# make
```

# Even more details #

```
openbci:~# apt-get install libboost-signals1.35*
```
gives:
```
The following NEW packages will be installed:
  gccxml libboost-date-time1.35-dev libboost-date-time1.35.0
  libboost-filesystem1.35-dev libboost-filesystem1.35.0 libboost-graph1.35-dev
  libboost-graph1.35.0 libboost-iostreams1.35-dev libboost-iostreams1.35.0
  libboost-program-options1.35-dev libboost-program-options1.35.0
  libboost-python1.35-dev libboost-python1.35.0 libboost-regex1.35-dev
  libboost-regex1.35.0 libboost-serialization1.35-dev
  libboost-serialization1.35.0 libboost-signals1.34.1 libboost-signals1.35-dev
  libboost-signals1.35.0 libboost-system1.35-dev libboost-system1.35.0
  libboost-test1.35-dev libboost-test1.35.0 libboost-thread1.35-dev
  libboost-thread1.35.0 libboost-wave1.35-dev libboost-wave1.35.0
  libboost1.35-dev libboost1.35-doc libicu-dev libicu38 python-celementtree
  python-dev python-elementtree python-support python2.5-dev
```

Python support is installed from deb, because:
```
python-protobuf depends on python-support (>= 0.90.0).
```

In genereal MX should work with .deb files as above with newest version available.