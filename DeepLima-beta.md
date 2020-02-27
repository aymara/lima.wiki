<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [LIMA 3.0 beta : 60+ languages with Deep Learning models](#lima-30-beta--60-languages-with-deep-learning-models)
  - [Performance](#performance)
    - [English](#english)
  - [French](#french)
  - [Installation](#installation)
    - [System dependencies](#system-dependencies)
    - [Svmtool++](#svmtool)
    - [Qhttpserver](#qhttpserver)
    - [TensorFlow](#tensorflow)
    - [Install LIMA](#install-lima)
    - [Install language models](#install-language-models)
      - [Tradeoff between word embedding size and analysis quality](#tradeoff-between-word-embedding-size-and-analysis-quality)
  - [Running LIMA 3.0 beta - DeepLIMA](#running-lima-30-beta---deeplima)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# LIMA 3.0 beta : 60+ languages with Deep Learning models

We are pleased to present the first beta of the new major version of LIMA, the LIbre Multilingual Analyzer, with state of the art performance and now fully multilingual with more than 60 language models available.

It was possible thanks to the [Universal Dependencies](https://universaldependencies.org/) initiative offering training corpora for numerous languages and to new deep learning-based neural models.

The LIMA features (configurability, pipelines…) making it very versatile and quick to adapt to new domains remain available with this version. In particular, the powerful [Modex (Extraction Modules) feature](https://github.com/aymara/lima/wiki/LIMA-User-Manual#creating-a-modex-extracting-new-kind-of-entities) can still be used in the same way.

:warning: **Note:** This is a beta version. Please note the following known problems:
* **Lemmatizer**: the lemmatization module is buggy. It will be corrected in a few days;
* **Speed**: current speed (around 100 w/s) is not acceptable for everyday use. This will be solved before the final release of version 3.0.
* **RAM consumption**: depending on the particular language model and word embeddings file size (see details below), it can take up to 32Gb of RAM.
* **UD Features**: currently LIMA can not output all UD features, even if they were present in training files.

## Performance

Current performance of LIMA in all supported languages is reported in [a dedicated page](DeepLima-evaluation). We report some of them below, for English and French only. The last column is the UDPipe F1 value reported [here](http://ufal.mff.cuni.cz/udpipe/models#universal_dependencies_25_models_performance) (accessed 2020/02/10).

### English

```
Metric     | Precision |    Recall |  F1 Score | UDPipe F1
-----------+-----------+-----------+-----------+-----------
Tokens     |     98.88 |     98.74 |     98.81 |      98.9
Sentences  |     81.14 |     74.58 |     77.72 |      77.4
UPOS       |     94.95 |     94.81 |     94.88 |      93.3
UFeats     |     90.93 |     90.80 |     90.86 |      94.2
LAS        |     80.78 |     80.67 |     80.72 |      77.0
```

## French

```
Metric     | Precision |    Recall |  F1 Score | UDPipe F1
-----------+-----------+-----------+-----------+-----------
Tokens     |     99.63 |     99.60 |     99.61 |      99.1
Sentences  |     86.65 |     81.14 |     83.81 |      87.5
UPOS       |     96.60 |     95.48 |     96.04 |      96.1
UFeats     |     89.87 |     88.83 |     89.35 |      95.0
LAS        |     82.85 |     81.90 |     82.37 |      82.1
```


## Installation

LIMA 3.0 beta is available for Ubuntu 18.04 only.

### System dependencies

To install them, you have to install some dependencies. Under Ubuntu 18.04, this is done with:
```bash
$ sudo apt install qt5-default libqt5xmlpatterns5 libqt5quick5 libboost-all-dev libenchant1c2a libtre5
```

### Svmtool++

Download the [latest version of svmtool++](https://github.com/aymara/svmtool-cpp/releases/latest).

Install it:
```bash
$ sudo apt install ./svmtool++-1.1.7-ubuntu16.deb
```
### Qhttpserver

Download the [latest version of qhttpserver](https://github.com/aymara/qhttpserver/releases/latest).

Install it:
```bash
$ sudo apt install ./qhttpserver-0.0.1-ubuntu16.deb
```
### TensorFlow

For its neural network based modules, LIMA depends on a specifically built version of TensorFlow. This was necessary because the default TensorFlow uses a non-standard build system and do not generate dynamically-linked libraries, which is a problem as soon as we have several plugins using it.

To make easy the installation of our own version of TF, we have set up a dedicated PPA (Ubuntu apt repository). For Ubuntu 18.04, you just have to run:

```bash
$ sudo apt-get install -y software-properties-common
$ sudo add-apt-repository -y ppa:limapublisher/ppa
$ sudo apt-get update
$ sudo apt-get install -y libtensorflow-for-lima-dev
```
### Install LIMA

Download [LIMA package](https://github.com/aymara/lima/releases/download/20200206000140-0b91f210/lima-3.0.0-beta.1+202002060001400100-0b91f210-Ubuntu18.04-x86_64.deb).

And install it:
```bash
$ sudo apt install ./lima-3.0.0-beta.1+202002060001400100-0b91f210-Ubuntu18.04-x86_64.deb
```

### Install language models

Download the language packages you need from the [Releases section](https://github.com/aymara/lima-models/releases) of lima-models repository. You can use as many language packages simultaneously as you need. Install each language package with `apt`. E.g.:

```bash
$ sudo apt install ./lima-deep-models-english_0.1.4_all.deb
```

#### Tradeoff between word embedding size and analysis quality

[fastText models published by Facebook](https://fasttext.cc/docs/en/crawl-vectors.html) include word embeddings with subword information. Original binary files are ~7Gb per language and this seems to be too much for practical usage. In [lima-models](https://github.com/aymara/lima-models) repository we distribute compressed (quantized) versions of these files (~600Mb per language). The quantization process slightly affects analysis quality. The following table reports the average effect on metrics calculated with original and two compressed embeddings.

```
Embedding size |   1.2Gb |   0.6Gb 
---------------+---------+---------
         UPOS  |  -0.01  |  -0.03
          UAS  |  -0.02  |  -0.05
          LAS  |  -0.03  |  -0.1
```

You can manually replace word embeddings with original binary (i.e. with subword information) files from fastText.cc or with less compressed ones we've [published separately](https://doi.org/10.5281/zenodo.3629537). In order to do this you have to put downloaded files to /usr/share/apps/lima/resources/TensorFlowMorphoSyntax/ud/ with the name fasttext-xxx.bin where xxx is a corresponding ISO639-3 language code (eng, fra...).

## Running LIMA 3.0 beta - DeepLIMA

Refer to the [LIMA user manual](LIMA-User-Manual) for detailed instructions. But in short, use the ud "language", the deepud pipeline and the 3 letters ISO639-3 language code to choose required language while using analyzeText:

```bash
$ analyzeText -l ud -p deepud --opts udlang:eng your-text-file.txt
```
