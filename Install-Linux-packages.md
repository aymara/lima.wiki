<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing LIMA on Linux](#installing-lima-on-linux)
    - [Svmtool++](#svmtool)
    - [Qhttpserver](#qhttpserver)
    - [TensorFlow](#tensorflow)
  - [Install LIMA](#install-lima)
    - [Install language models](#install-language-models)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing LIMA on Linux

LIMA uses the [Travis CI](https://travis-ci.org/) continuous integration service to build new Linux packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to GitHub as a new release. Currently (January 2019), packages are built for Debian 9.4, Ubuntu 16.04 and Ubuntu 18.04.

To install them, you have to install some dependencies. Under Ubuntu 18.04, this is done with:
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
### TensorFlow

For its neural network based modules, LIMA depends on a specifically built version of TensorFlow. This was necessary due to the fact that by default TensorFlow uses a non-standard build system and do not generate dynamically-linked libraries, which is a problem as soon as we have several plugins using it. 

To make easy the installation of our own version of TF, we have set up a dedicated PPA (Ubuntu apt repository). From Ubuntu 18.04 up, you just have to run:

```bash
$ sudo apt-get install -y software-properties-common
$ sudo add-apt-repository -y ppa:limapublisher/ppa
$ sudo apt-get update
$ sudo apt-get install -y libtensorflow-for-lima-dev
```
## Install LIMA
Download [LIMA package](https://github.com/aymara/lima/releases/latest). There is two different packages for Ubuntu 18.04. The basic one and one with support for neural-network-based Named Entity Recognition (there will be other neural-based modules in the near future). The latter is using the TensorFlow deep learning library. Its package name is lima-tf.

And install them. For the Tensor:
```bash
$ sudo apt install lima-XXX.deb
```

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.

### Install language models
Download corresponding language packages from [Releases section](https://github.com/aymara/lima-models/releases) of lima-models repository. You can use as many language packages simultaneously as you need. Install each language package with dpkg command. For example:

```bash
$ sudo dpkg -i lima-deep-models-english_0.1.4_all.deb
```
Use 3 letters ISO639-3 language code to choose required language while using analyzeText:

```bash
$ analyzeText -l ud -p deepud --opts udlang:eng your-text-file.txt
```