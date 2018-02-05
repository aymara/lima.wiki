<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing LIMA on Ubuntu 14.04](#installing-lima-on-ubuntu-1404)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing LIMA on Ubuntu 14.04

LIMA uses the [Travis CI](https://travis-ci.org/) or the [Semaphore CI](https://semaphoreci.com/) continuous integration service to build new Ubuntu 14.04 packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to GitHub as a new release. 

## Install some dependencies

### Ubuntu packages
```bash
$ sudo apt-get install qt5-default libqt5xmlpatterns5 libqt5quick5 libqt5declarative5 libboost-all-dev libenchant1c2a 
```

### Svmtool++

Download the [latest version of svmtool++](https://github.com/aymara/svmtool-cpp/releases/latest).

Install it:
```bash
$ sudo dpkg -i svmtool++-1.1.7-ubuntu14.deb
```
### Qhttpserver

Download the [latest version of qhttpserver](https://github.com/aymara/qhttpserver/releases/latest).

Install it:
```bash
$ sudo dpkg -i qhttpserver-0.0.1-ubuntu14.deb
```
## Install LIMA
Download [LIMA packages](https://github.com/aymara/lima/releases/latest).

And install them:
```bash
$ sudo dpkg -i lima*-ubuntu14.deb
```

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.
