## General Philosophy

## Install methodology

The installation of iLOVECLIM depends on a few packages to function correctly. For simplicity, these packages have been ported within the [[LIPaS|https://github.com/dmr-dj/LIPaS]] package installer. What is left for the user to do is to ensure the presence of a C/C++ compiler, a FORTRAN compiler and a netCDF library that is compiled with those two (both the C and the FORTRAN part of the netCDF).  
Definition of the compilers and netCDF libraries is done through a machine-specific configuration file that can be found in LIPaS itself. With modern netCDF versions, it is easy to generate using the appropriate commands: 
    nc-config
    nf-config

## LIPaS setup

First, simply retrieve the LIPaS installer:
    
    git clone https://github.com/dmr-dj/LIPaS

Then edit the configuration in *configs* where each directory is a machine name (or part of a machine name following regex) and each file defines a compiler-specific configuration file. Look at those present for inspiration.
Once appropriately edited, you can run LIPaS once to see if this was correct:

    ./lipas.sh

(you can add the *-v* option to get verbose output). 

The ask LIPaS to install the packages you need:

    ./lipas -p semver,ncio,UUID-fortran,lapack