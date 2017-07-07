<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing LIMA on Ubuntu 12.04](#installing-lima-on-ubuntu-1204)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing LIMA on Ubuntu 12.04

LIMA uses the [Travis CI](https://travis-ci.org/) continuous integration service to build new Ubuntu 12.04 packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to the [Bintray](https://bintray.com/) binary files distribution platform. 

LIMA depends on some recent software versions that are not natively available on the Travis CI Ubuntu 12.04 infrastructure. Thus, several steps are needed to fulfil the dependencies of LIMA packages for Ubuntu 12.04. These steps are described below:

```bash
$ sudo add-apt-repository --yes ppa:kubuntu-ppa/backports
$ sudo apt-get update -qq
$ sudo add-apt-repository --yes ppa:beineri/opt-qt532
$ sudo apt-get update -qq
$ sudo apt-get install -qq -y qt53base  qt53tools
$ sudo apt-get install -qq -y libboost1.48-all-dev  libenchant-dev python-nltk gawk
$ wget https://bintray.com/artifact/download/kleag/ubuntu-12.04/16.1/qhttpserver-0.0.1-Linux.deb
$ sudo dpkg -i qhttpserver-0.0.1-Linux.deb
$ wget https://bintray.com/artifact/download/kleag/ubuntu-12.04/5.1/svmtool%2B%2B-1.1.7-Linux.deb
$ sudo dpkg -i svmtool++-1.1.7-Linux.deb
```

After installing these dependencies, you can dowload the latest three LIMA packages: 

[ ![Download](https://api.bintray.com/packages/kleag/ubuntu-12.04/lima/images/download.svg) ](https://bintray.com/kleag/ubuntu-12.04/lima/_latestVersion). 

And install them:
```
$ sudo dpkg -i lima*.deb
```
Lastly, before being able to use LIMA, you must define or update the `LD_LIBRARY_PATH` environment variable for the programs to be able to find the Qt 5.3 libraries installed beforehand:

`$ export LD_LIBRARY_PATH=/opt/qt532/lib:$LD_LIBRARY_PATH`

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.