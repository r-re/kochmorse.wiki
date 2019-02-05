KochMorse is a [Qt5](http://qt-project.org/) application. Hence it is pretty platform independent. It runs under [Linux](https://github.com/hmatuschek/kochmorse/wiki/Install#linux), [MacOS X](https://github.com/hmatuschek/kochmorse/wiki/Install#macos-x) and [Windows](https://github.com/hmatuschek/kochmorse/wiki/Install#windows). Below you will find detailed instructions how to install Koch Morse under the respective OS.

# Linux

I provide some pre-build binary packages though the [openSuSE build service](https://build.opensuse.org/) and [launchpad](https://launchpad.net/~hmatuschek). These services allow to build and distribute binary packages via native package repositories. By adding one of these repositories to your list of software sources, you gain two advantages. First of all, the necessary dependencies of KochMorse are installed automatically and secondly, you will get updates of KochMorse automatically.

Below, I describe how the repositories are added for openSuSE, Fedora and Ubuntu and KochMorse is installed. Alternatively, you may follow the [instructions](http://software.opensuse.org/download.html?project=home%3Ahannesmatuschek%3AKochMorse&package=kochmorse) provided by the openSuSE build service.

## Ubuntu

Under Ubuntu execute the following to add my PPA to your list of software sources

    sudo apt-add-repository ppa:hmatuschek/ppa

Finally, update the package database by calling

    sudo apt-get update

from command line. Now, you can install KochMorse by calling

    sudo apt-get install kochmorse


## Fedora

Under Fedora, it is possible to add the corresponding repository by a single call automatically. Simply execute

    yum-config-manager --add-repo https://github.com/hmatuschek/kochmorse/raw/master/dist/linux/kochmorse.fedora.repo

and then 

    yum-config-manager --enable KochMorse

to add the repository. Finally, install KochMorse by calling

    yum install kochmorse 


## OpenSuSE

Under openSuSE Leap 15.0, execute the following line on a command line

    zypper addrepo --check --name "Koch Morse"  \
      http://download.opensuse.org/repositories/home:/hannesmatuschek:/KochMorse/openSUSE_Leap_15.0/ \
      kochmorse

under openSuSE Leap 42.3, execute 

    zypper addrepo --check --name "Koch Morse"  \
      http://download.opensuse.org/repositories/home:/hannesmatuschek:/KochMorse/openSUSE_Leap_42.3/ \
      kochmorse

and under openSuSE Tumbleweed, execute 

    zypper addrepo --check --name "Koch Morse"  \
      http://download.opensuse.org/repositories/home:/hannesmatuschek:/KochMorse/openSUSE_Tumbleweed/ \
      kochmorse

Then, install KochMorse by executing

    zypper install kochmorse


## Building Kochmorse from sources

The following procedure describes how to build Kochmorse from its sources under Ubuntu. Some of the package names will be different on other Linux distributions. First, get the sources of the latest [release](https://github.com/hmatuschek/kochmorse/releases), named "Source code (tar.gz)". 

Kochmorse depends on the Qt5 library for the graphical user interface and cmake for the build process. You will need to install these libraries and tools including their development packages. Under Ubunut, this can be done my calling

    sudo apt-get install build-essential cmake qtbase5-dev qtmultimedia5-dev 

Now, you are ready to build Kochmorse. First unpack the downloaded archive with

    tar -xf kochmorse-X.X.X.tar.gz

where X.X.X should be replaced with the version number of the downloaded archive. This will unpack the archive content into a directory with the same name, i.e. "kochmorse-X.X.X". Change into that directory and create a "build" directory with

    cd kochmorse-X.X.X
    mkdir build
    cd build

Now configure the build with cmake by calling 

    cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=RELEASE ..

If this step fails, please check if all required packages are installed. If this step succeeds, you are ready to finally build and install Kochmorse with make by calling 

    make
    sudo make install

Now, Kochmorse should be installed and can be started from the command line by calling

    kochmorse

or from the list of programs in your desktop environment.


# MacOS X

Download the DMG file from latest [release](https://github.com/hmatuschek/kochmorse/releases). It contains the `KochMorse.app`. Simply drag it into your *Applications* folder.

# Windows

Download the *kochmorse-x.x.x-setup.exe* file from latest [release](https://github.com/hmatuschek/kochmorse/releases). Execute it to install KochMorse.

# Trouble shooting 

## Problem -- no sound and debug message "Warning: Audio format is not supported by device"

This problem may be related to missing qt multimedia plugins. Under Ubuntu this can be fixed via
    
    sudo apt-get install libqt5multimedia5-plugins

