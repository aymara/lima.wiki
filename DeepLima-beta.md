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
* **Speed**: current speed (around 100 w/s) is not acceptable for everyday use. This will be solved before the final release of version 3.0.
* **RAM consumption**: depending on the particular language model and word embeddings file size (see details below), it can take up to 32Gb of RAM.

## Performance

Current performance of LIMA in all supported languages is reported in [a dedicated page](https://github.com/aymara/lima-models/blob/master/eval.md). We report some of them below, for English and French only.

### eng English-EWT
| Tool | Mode | Tokens | Sentences | Words | UPOS | UFeats | Lemmas | UAS | LAS | Speed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| lima | raw | 98.85 | 85.14 | 98.85 | 94.89 | 90.81 | 94.17 | 85.15 | 82.06 | 245 |
| lima | gold-tok | 100 | 100 | 100 | 95.95 | 91.86 | 95.09 | 87.91 | 84.65 | 254 |
| udpipe | raw | 98.9 | 86.92 | 98.9 | 93.34 | 94.3 | 95.45 | 81.83 | 78.64 | 1793 |
| udpipe | gold-tok | 100 | 100 | 100 | 94.43 | 95.37 | 96.41 | 84.4 | 81.08 | **2281** |
| udify | gold-tok | 100 | 100 | 100 | **96.29** | **96.19** | **97.39** | **91.12** | **88.53** | 92 |

### fra French-Sequoia
| Tool | Mode | Tokens | Sentences | Words | UPOS | UFeats | Lemmas | UAS | LAS | Speed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| lima | raw | 99.69 | 84.22 | 97.94 | 96.06 | 89.28 | 94.91 | 85.09 | 82.4 | 291 |
| lima | gold-tok | 100 | 100 | 100 | **98.25** | 91.33 | 96.91 | 89.1 | 86.48 | 300 |
| udpipe | raw | 99.79 | 87.5 | 99.09 | 96.1 | 94.93 | 96.93 | 84.85 | 82.09 | **3349** |
| udpipe | gold-tok | 100 | 100 | 100 | 97.08 | **95.84** | **97.82** | 86.83 | 84.13 | **3349** |
| udify | gold-tok | 100 | 100 | 100 | 97.93 | 89.41 | 97.24 | **92.07** | **89.22** | 86 |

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

Alternatively you can use install_models.py script to download and install models to user's home directory (i.e. without sudo):

```bash
$ install_models.py -l english
```

This [README.md](https://github.com/aymara/lima-models/blob/master/README.md) explains how to make models in ~/.lima visible for analyzeText.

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

To analyze tokenized text (.conllu input file) use deepud-pretok pipeline:

```bash
$ analyzeText -l ud -p deepud-pretok --opts udlang:eng your-text-file.conllu
```
