<img src="screen/logoRNAdetectorBlack.png" width="300" hight="200">

***RNAdetector*** is a cross-platform application backed by a customized docker image to minimize the dependencies. The supported operating systems are:
- Windows Professional
- macOS
- Linux

***RNAdetector*** can also be installed in public cloud environments provided by users such as ***Windows Azure***, ***Google Cloud***, and ***Amazon AWS***. For more details concerning how to install RNAdetector in your cloud please refer to [here](https://github.com/alessandrolaferlita/RNAdetector/wiki/Cloud-Install).

This page details the setup procedure on the major platforms.

## System Requirements
### Minimum System Requirements
- **Processor**: 6 cores processor
- **RAM**: 16GB
- **Hard drive**: 1Tb (space is required to store the analysis of multiple samples)
- **Internet Connection**: internet connection is needed only for the setup process and the download of genome/transcriptome packages. After the installation has been completed no connection is required.
### Recommended System Requirements
- **Processor**: 8 cores processor or greater
- **RAM**: 32GB or more
- **Hard drive**: 2Tb or more (space is required to store the analysis of multiple samples)
- **Internet Connection**: internet connection is needed only for the setup process and the download of genome/transcriptome packages. After the installation has been completed no connection is required.

## Installation on Windows Professional
- Install **Docker Desktop** in your computer by downloading the installer at this link [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows/). When prompted, ensure to enable the Hyper-V Windows Features or WSL2 (available only for Windows 10 2004 or later). For Windows 10, WSL2 option is suggested.
- Now that **Docker Desktop** is running, you can install **RNAdetector** by downloading its package from our [website](https://rnadetector.atlas.dmi.unict.it/) and following the instructions on the installation wizard.


## Installation on macOS
- First check **Docker Desktop** system requirements at this [page](https://docs.docker.com/docker-for-mac/install/#system-requirements)
- Install **Docker Desktop** in your computer by downloading the installer at this link [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac/) and following the instructions.
- Now that **Docker Desktop** is running, download **RNAdetector** package from our [website](https://rnadetector.atlas.dmi.unict.it/).
- Extract ***RNAdetector*** package and copy its content to the Applications folder.
- Now you can complete ***RNAdetector*** installation by running the application and following the instructions.

## Installation on Linux
- First install **Docker** in your computer by following the procedure for your linux distribution.
- Add your user account to the _docker_ group. In most distribution you can get your username with the `whoami` command, and add it to the docker group using the following command:
```console
foo@bar:~$ sudo usermod -aG docker YOUR_USER_NAME
```
- After adding your user account to _docker_ group, you will need to log out and log in to activate the changes.
- Download the ***RNAdetector*** package most suited for your distribution from our [website](https://rnadetector.atlas.dmi.unict.it/).
- Install the package using your distribution package manager.
- Now **RNAdetector** should be in your application list.