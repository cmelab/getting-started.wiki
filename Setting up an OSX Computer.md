### **Welcome!!!**

* First things first, let's get Python downloaded! To download Python, go to the [Python Website](https://www.python.org/downloads/) and download the newest version for Mac OS X. Follow the instructions on your computer to download it and make sure it exists by either running
    * `python --version` OR
    * `python` (to exit use `exit()`)

* Next, let's install [Homebrew](https://brew.sh), the missing package for macOS! This will make our lives a lot easier when trying to install other things later. Run the below command

      `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

      If you are having issues with Homebrew or something isn't downloading correctly, `brew doctor` is a great command to check and see what is going on. You may also need to do `brew upgrade` if things still aren't working.

* Now install some much needed packages!
    * `brew install git`
    * `brew install make`
    * `brew install build-essential`
    * `brew install rewrap`
    * `brew install wget`

* Since git is installed now, clone **cme_utils** and **getting_started** from Bitbucket since they have important settings that we use to run our simulations and code.

* Install [VMD](https://www.ks.uiuc.edu/Research/vmd/)! This allows you to visualize the gsd files we make when running simulations. You will have to make an account to do this. Then, run the following things:
    * `git clone https://github.com/mphoward/gsd-vmd` ([github link](https://github.com/mphoward/gsd-vmd))
    * `cd gsd-vmd`
    * `mkdir build && cd build`
    * `cmake ..`
    * `make install`