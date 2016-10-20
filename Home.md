#Dinrhiw2 read me first

Developed between 2002-2004, 2013-2016. Picture: GB-RBM reconstructed data (red) from examples (green). Variance of input data is approximated more or less correctly.

![GB-RBM reconstructed data (red) from examples (green)](https://github.com/cslr/dinrhiw2/blob/RBM_test/docs/eight8-reconstruct2.png)

Machine learning component contains: 

  * unix commands line tools to do machine learning from scripts (nntool, dstool)
  * multistart L-BFGS neural network 2nd order optimizer
  * basic BayesianNeuralNetwork using adaptive hybrid monte carlo sampling
  * principal component analysis (PCA) and independent component analysis (ICA) preprocessing methods including symmetric eigenvalue decomposition code (eig)
  * multistart gradient descent optimizer for neural networks
  * multi-threaded (multicore CPUs) code to support parallel search
  * uses BLAS interface for matrix/vector math which is optimized for speed
  * supports comma-separated CSV ascii file import/export
  * experimental branch (RBM_test) has support for _deep learning_ building blocks for DBN (GB-RBM and BB-RBM)..

Additionally, the library contains basic linear algebra and various other general computer science algorithms like radix sorting (for floating point numbers through conversion code O(N)), hermite curve interpolation and cryptography (AES, DES..), arbitrary precision numbers C++ library etc. The compiler used is GCC <https://gcc.gnu.org/> and the build process uses GNU Makefile and autoconf. The library also uses few C++11 features meaning that only the newest GCC C++ compilers are likely to work. 

Compiles both on Linux and on Windows (GCC).

## LICENSE

Releases are distributed using GNU GPL license. Links with other BSD-style libraries (zlib, gmp and blas).

Commercial license is available for willing to pay. Contact author(s) for details. 
Author(s) (Tomas Ukkonen) keep full rights to use library in any way he or she wants in the future  
including releases under different licenses.

## PLAN

There are no current plans to add new functionality but to do proper testing and bugfixing. If someone has motivation and time, implementing advanced methods like deep boltzmann machines and variational bayesian methods would be interesting. 

## DOCUMENTATION

class nnetwork<>

class dataset<>

class BFGS<>

class BFGS_nnetwork<> (neural network BFGS optimizer)

class NNGradDescent<> (parallel neural network gradient descent)

class HMC<> (parallel hamiltonian monte carlo sampling for neural networks)

tools/nntool

tools/dstool


are the primary classes and tools to look at and use. Also read HowToLearnFromData page. Those interested in deep learning, read docs/RBM_notes.tm and src/neuralnetwork/tst/test.cpp: rbm_test() and look at classes:

class GBRBM<>

class BBRBM<> (not implemented yet!) (see class RBM<>)

class DBN<> (work in progress, untested)

Currently it is not possible to convert trained DBN into supervised neural network (TODO) nor optimize the whole DBN network globally (optimization happens one layer at the time).

For mathematical documentation, read: [RBM notes](https://github.com/cslr/dinrhiw2/blob/RBM_test/docs/RBM_notes.pdf) and [bayesian neural network notes](https://github.com/cslr/dinrhiw2/blob/RBM_test/docs/bayesian_neural_network_notes.pdf).

## TODO

  * stacked restricted deep boltzman machines for pre-training (deep) neural networks
  * cleanup the code and remove classes that are not needed and don't belong to this library
  * improve threading code: fix known minor race conditions in parallel code
  * try to remove few direct x86 dependencies (cpuid instruction)
  * test and improve algorithms so that they work well with real-world data: MNIST handwritten digits training data (784 dimensional input data) 
  * PROPER DOCUMENTATION
  * small things: write bash autocomplete scripts for nntool and dstool


## PLATFORMS 

The software has been developed in Linux (x86 and amd64). It compiles with MINGW/Windows compiler but crashes because of strange bugs. It has been reported to work correctly in Cygwin 32bit environment (but cygwin license is a problem). Currently there are few x86 specific instructions (CPUID) and assumptions (size of int and float etc) so only x86 and amd64/x86_64 are fully supported.

## DONATE

If you like this software and want it to be successful, please 

[https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=7SH2EQU7RAY82 donate money].

Bitcoin donations: 33B9grUdi7YfgCv7A8mAAHJ7urj6sJnTWL

## CONTACT DETAILS

Tomas Ukkonen [mailto:tomas.ukkonen@iki.fi]

GitHub is now (2015) the official location of this project.
