# General Philosophy

## Install methodology

The installation of iLOVECLIM depends on a few packages to function correctly. For simplicity, these packages have been ported within the [[LIPaS|https://github.com/dmr-dj/LIPaS]] package installer. What is left for the user to do is to ensure the presence of a C/C++ compiler, a FORTRAN compiler and a netCDF library that is compiled with those two (both the C and the FORTRAN part of the netCDF).  
Definition of the compilers and netCDF libraries is done through a machine-specific configuration file that can be found in LIPaS itself. With modern netCDF versions, it is easy to generate using the appropriate commands: 
    nc-config
    nf-config

## Compiler choice

The install process should rely on one version of a complete suite of netCDF library, C compiler and FORTRAN compiler. The LIPaS install may prompt you to use one or more of them. Whatever your choice, be *consistent*: if you start the installation with one, carry it throughout. 

# Install process

## LIPaS setup

First, simply retrieve the LIPaS installer:
    
    git clone https://github.com/dmr-dj/LIPaS

Then edit the configuration in *configs* where each directory is a machine name (or part of a machine name following regex) and each file defines a compiler-specific configuration file. Look at those present for inspiration.
Once appropriately edited, you can run LIPaS once to see if this was correct:

    ./lipas.sh

(you can add the *-v* option to get verbose output). 

The ask LIPaS to install the packages you need:

    ./lipas.sh -p semver,ncio,UUID-fortran,lapack,face

## iLOVECLIM checkout

Clone the git iloveclim directory to a fresh installation (replace "your_new_iloveclim" by your own directory name)

    git clone --recursive https://github.com/FRATRES-E/iloveclim.git your_new_iloveclim 

Just a comment : the iloveclim code is now public in FRATRES-E, but all our beloved installation and running tools are not. Hence you need to be part of the iloveclim-users team to get the submodule "i-operator" that does that part of the work.

Get the standard input data (not part of iLOVECLIM anymore) at LSCE, something like, within the iLOVECLIM directory:

    wget https://dods.lsce.ipsl.fr/iloveclim-dmr/ilcm-inps/inputs_iloveclim-2025-10-08.tar.bz2

Unpack that previous package in the iLOVECLIM main directory with:

    tar -xvjf inputs_iloveclim-2025-10-08.tar.bz2

You are now ready for the install process.

## iLOVECLIM Installation

First, we need to generate the makefile and make.macros/libinc files through lipas. Go to your LIPaS directory and perform something like:

    ./lipas.sh -g absolute_path_towards_iloveclim_dir/i-operator/i-operator.toml

Then get back to the iLOVECLIM directory, in the i-operator subfolder. 
Create an auto.lipas file using:

    ls ${HOME}/.lipas/config/*/*/conf.* > config/auto.lipas

(SANITY CHECK: auto.lipas should contain a path to one existing file)

Then, back to your iLOVECLIM folder, perform:

    ./i-operator/Niloveclim_install-FRATRES.sh

... that's it!!!

# Machine specific setup

## obelix @LSCE

For the gfortran installation use:

    module load netcdf/4.9.2-gcc14-acc
    module load gcc/14.2.0-openacc

For the intel FORTRAN installation use:

    module load intel-fcomp/2020
    module load hdf5/1.10.5
    module load netcdf/4.7

WARNING: FROG external permafrost library is currently incompatible with an intel FORTRAN installation process

# Code update

The setup is based on a submodule system. The i-operator submodule will only update if the version of the i-operator is updated in the commits of iLOVECLIM base code and if you use the following:

    git pull && git pull --recurse-submodules && git submodule update 

which forces git to update the submodules as well. A more usual:

    git pull

will only update the iLOVECLIM base model and not the submodules.