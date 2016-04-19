## How to use ?

PML is a header-only C++ library, which requires [GSL](http://www.gnu.org/software/gsl/) and [Cblas](http://www.netlib.org/blas/) to be installed a priori. Once you download the *pml.hpp*, you can include it in your source file and compile your code with the following additional compiler options 

    -std=c++11 -lgsl -lgslcblas