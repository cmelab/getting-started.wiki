#Conda

Conda is an OS agnostic package manger that makes it easy to install python packages that have non-pure python dependencies. For example, a python package that might make use of some FORTRAN package. Without conda, you would have to install the FORTRAN package separately and ensure that the python package can find the FORTRAN code.

Conda also makes it easy to seamlessly switch between python2 and python3, as well have multiple versions of the same package installed. For example, you may have some project or code that expects matplotlib v1.3, and another project that expects matplotlib v2. Using a conda virtual environment will allow you to switch between the two, without having to modify your $PATH manually.

* TODO:Link to miniconda3 install documentation
* TODO:Link to conda virtual environment documentation/quick start guide
* TODO:Create example using one of cme lab's repositories (our mbuild example repo would be a good candidate).