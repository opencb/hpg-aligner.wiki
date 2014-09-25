## Download
You can download the project by invoking the following commands:

    git clone https://github.com/opencb/hpg-aligner.git
    cd hpg-aligner
    git submodule update --init

If git is not install in your computer, you can try:

For Ubuntu and Debian

    apt-get install git

For Centos and Fedora

    yum install git

## Building
For the most recent HPG Aligner version, choose the 'master' Git branch (both for the hpg-libs and HPG Aligner):

    cd lib/hpg-libs
    git checkout master
    cd ../..
    git checkout master


To build the HPG Aligner application you need **GCC, Scons, zlib, curl, xml, curses, gsl and check**. If some of they are not install in your system, you can try:

For Ubuntu and Debian

    apt-get install gcc
    apt-get install scons   
    apt-get install zlib1g-dev libcurl4-gnutls-dev libxml2-dev libncurses5-dev libgsl0-dev check

For Centos and Fedora
    
    yum install gcc
    yum install scons
    yum install zlib-devel libcurl-devel libxml2-devel ncurses-devel gsl-devel check-devel

Finally, use Scons to build the HPG Aligner application:

    scons
