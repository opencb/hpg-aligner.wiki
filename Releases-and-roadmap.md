# Releases

Most significant past releases and features are described below.

## v2.0 (_2014_)
The main change in this release was a new index implementation based on **_Suffix Arrays (SA)_**, this allowed a much higher performance at the cost of a higher memory consumption which is affordable by current high-end nodes.
Other significant improvements in this release include a much higher sensitivity and specificity by improving the alignment quality and the possibility of aligning reads with adaptors. HPG Aligner also performs an indel realignment of mappings and a base quality score recalibration.

Select a link of the list below to download the HPG Aligner v2.0 binary for Debian, Ubuntu, Fedora and Centos distributions. OS versions shown on the list are the the minimum versions supported.

* [Ubuntu 14.04 LTS x86_64](bin/hpg-aligner-2.0.0-Ubuntu_14.04_LTS-x86_64)
* [Centos 6.5 x86_64](bin/hpg-aligner-2.0.0-Centos_6.5-x86_64)
* [Debian 7.6 x86_64](bin/hpg-aligner-2.0.0-Debian_7.6.0-x86_64)
* [Fedora 20 x86_64](bin/hpg-aligner-2.0.0-Fedora_20-x86_64)

## v1.0 (_2012-2013_)
This first stable release focused in the design and implementation of HPC libraries, such as SSE4 version of Smith-Waterman, for building a high-quality NGS aligner.
The index used in first release was **_Burrows-Wheeler Transform (BWT)_**, this allowed to achieve a very good performance while keeping the memory footprint small.

# Roadmap

Right now we are actively working on other features aimed to **v2.1** version due to Q4 2014

## Coming features
WIP