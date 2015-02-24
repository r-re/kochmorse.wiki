KochMorse is a [Qt5](http://qt-project.org/) application using [portaudio](http://www.portaudio.com/) as its audio backend. Hence it is pretty platform independent. It runs under Linux, MacOS X and Windows. Below you will find detailed instructions how to install Koch Morse under the respective OS.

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

Under openSuSE 13.1, execute the following line on a command line

    zypper addrepo --check --name "Koch Morse"  \
      http://download.opensuse.org/repositories/home:/hannesmatuschek:/KochMorse/openSUSE_13.1/ \
      kochmorse

and under openSuSE 13.2, execute 

    zypper addrepo --check --name "Koch Morse"  \
      http://download.opensuse.org/repositories/home:/hannesmatuschek:/KochMorse/openSUSE_13.2/ \
      kochmorse

Then, install KochMorse by executing

    zypper install kochmorse

# MacOS X

Download the DMG file from latest [release](https://github.com/hmatuschek/kochmorse/releases). It contains the `KochMorse.app`. Simply drag it into your *Applications* folder.

# Windows

Download the *kochmorse-x.x.x-setup.exe* file from latest [release](https://github.com/hmatuschek/kochmorse/releases). Execute it to install KochMorse.
