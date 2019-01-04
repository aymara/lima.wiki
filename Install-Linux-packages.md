<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing LIMA on Ubuntu 16.04](#installing-lima-on-ubuntu-1604)
    - [Svmtool++](#svmtool)
    - [Qhttpserver](#qhttpserver)
  - [Install LIMA](#install-lima)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing LIMA on Linux

LIMA uses the [Travis CI](https://travis-ci.org/) continuous integration service to build new Linux packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to GitHub as a new release. Currently (January 2019), packages are built for Debian 9.4, Ubuntu 16.04 and Ubuntu 18.04.

To install them, you have to install some dependencies. Under Ubuntu 16.04, this is done with:
```bash
$ sudo apt-get install qt5-default libqt5xmlpatterns5 libqt5quick5 libqt5declarative5 libboost-all-dev libenchant1c2a libtre5
```

### Svmtool++

Download the [latest version of svmtool++](https://github.com/aymara/svmtool-cpp/releases/latest).

Install it:
```bash
$ sudo dpkg -i svmtool++-1.1.7-ubuntu16.deb
```
### Qhttpserver

Download the [latest version of qhttpserver](https://github.com/aymara/qhttpserver/releases/latest).

Install it:
```bash
$ sudo dpkg -i qhttpserver-0.0.1-ubuntu16.deb
```
## Install LIMA
Download [LIMA package](https://github.com/aymara/lima/releases/latest).

And install them:
```bash
$ sudo dpkg -i lima-*-Ubuntu16.04-x86_64.deb
```

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.
