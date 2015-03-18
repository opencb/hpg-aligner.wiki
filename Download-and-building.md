## Download
In order to download the project from the GitHub repository, you need to install _**git**_ in your system.
* To install _**git**_ in Ubuntu and Debian systems, run:
    `apt-get install git`

* To install _**git**_ in Centos and Fedora systems, run:
    `yum install git`

Once _**git**_ installed, you download the project by by invoking the following _git_ commands:

    git clone https://github.com/opencb/hpg-aligner.git
    cd hpg-aligner
    git submodule update --init

## Building
For a HPG Aligner's stable version, choose the git branch _master_, both for hpg-aligner and hpg-libs. The branch _develop_ contains the most recent HPG Alinger version.

    cd lib/hpg-libs
    git checkout master
    cd ../..
    git checkout master

For MPI HPG Aligner (only available for RNA)  choose the git branch _develop-mpi_

    cd lib/hpg-libs
    git checkout develop-mpi
    cd ../..
    git checkout develop-mpi

To build the HPG Aligner application you need to install in your system:
* the libraries:
    * _**zlib**_
    * _**curl**_
    * _**xml**_
    * _**curse**_
    * _**gsl**_
    * _**check**_

* and the applications:
    * _**gcc**_
    * _**scons**_

To build the MPI HPG Aligner application you need to install in your system the other libraries and applications and:
    * _**mvapich2**_ or _**openMPI**_
    * _**Tcmalloc**_

For Ubuntu and Debian, you can install them using the following commands:

    apt-get install gcc
    apt-get install scons   
    apt-get install zlib1g-dev libcurl4-gnutls-dev libxml2-dev libncurses5-dev libgsl0-dev check

Anf foror Centos and Fedora:
    
    yum install gcc
    yum install scons
    yum install zlib-devel libcurl-devel libxml2-devel ncurses-devel gsl-devel check-devel

Finally, use Scons to build the HPG Aligner application:

    scons

To build MPI HPG Aligner

If the compliation succeeds, the binary _**hpg-aligner**_ will be created in the folder _bin_:

    bin/hpg-aligner