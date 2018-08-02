# Why Docker #

See this [link](https://towardsdatascience.com/docker-for-data-science-4901f35d7cf9) for a quick primer on why docker is a great tool for doing (data) science. 

# Installing Docker #

## OSX ##
---------
[Reference](https://docs.docker.com/docker-for-mac/install/) 

### Preflight Notes ###
* Docker for Mac requires OS X El Capitan 10.11 or newer macOS
* VirtualBox prior to version 4.3.30 must NOT be installed (it is incompatible with Docker for Mac). If you have a newer version of VirtualBox installed, it’s fine.

### Installation ### 
https://download.docker.com/mac/stable/Docker.dmg

## Linux (labtops) ##
---------------------

### Installation ###


```
#!bash

sudo apt install docker
sudo usermod -a -G docker $USER 
```
Now completely log out (when in doubt, reboot)


# Using Docker #
----------------

Docker will automatically download containers for you:

```
#!bash

docker run -itp 8888:8888 cmelab/mbuild:latest jupyter notebook --notebook-dir=/home/ --ip='*' --port=8888 --no-browser --allow-root
```

# Why Singularity #


singularity pull  shub://mikemhenry/cme-lab-images:hoomd