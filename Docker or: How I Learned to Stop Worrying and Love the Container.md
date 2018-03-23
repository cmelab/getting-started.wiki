# Installing Docker #

## OSX ##

[Reference](https://docs.docker.com/docker-for-mac/install/) 

### Preflight Notes ###
* Docker for Mac requires OS X El Capitan 10.11 or newer macOS
* VirtualBox prior to version 4.3.30 must NOT be installed (it is incompatible with Docker for Mac). If you have a newer version of VirtualBox installed, it’s fine.

### Installation ### 
https://download.docker.com/mac/stable/Docker.dmg

## Linux (labtops) ##

### Installation ###


```
#!bash

sudo apt install docker
sudo usermod -a -G docker $USER 
```
Now completely log out (when in doubt, reboot)


# Using Docker #


```
#!bash

#docker pull frolvlad/alpine-miniconda3

docker pull cmelab/tutorials
docker run -it --rm -p 8888:8888 cmelab/tutorials:latest
```