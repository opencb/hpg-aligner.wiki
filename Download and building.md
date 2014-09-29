## Download
In order to download the project from the repository, you need to install _**git**_ in your system.
* To install _**git**_ in Ubuntu and Debian systems, run:
    `apt-get install git`

* To install _**git**_ in Centos and Fedora systems, run:
    `yum install git`

Once _**git**_ installed, you download the project by by invoking the following _git_ commands:

    git clone https://github.com/opencb/hpg-aligner.git
    cd hpg-aligner
    git submodule update --init

## Building
For the most recent HPG Aligner version, choose the 'master' Git branch (both for the hpg-libs and HPG Aligner):

    cd lib/hpg-libs
    git checkout master
    cd ../..
    git checkout master


To build the HPG Aligner application you need **GCC, Scons, zlib, curl, xml, curses, gsl and check**. If some of they are not install in your system, you can try:

For Ubuntu and Debian:

    apt-get install gcc
    apt-get install scons   
    apt-get install zlib1g-dev libcurl4-gnutls-dev libxml2-dev libncurses5-dev libgsl0-dev check

For Centos and Fedora:
    
    yum install gcc
    yum install scons
    yum install zlib-devel libcurl-devel libxml2-devel ncurses-devel gsl-devel check-devel

Finally, use Scons to build the HPG Aligner application:

    scons

The created binary is called _**hpg-aligner**_ and is stored in the folder _bin_:

    bin/hpg-aligner
