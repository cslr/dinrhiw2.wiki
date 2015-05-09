#summary read me first

Developed between 2002-2004, 2013-2015.

Machine learning component contains: 

  * unix commands line tools to do machine learning from scripts (nntool, dstool)
  * multistart L-BFGS neural network 2nd order optimizer
  * basic BayesianNeuralNetwork using adaptive hybrid monte carlo sampling
  * principal component analysis (PCA) and independent component analysis (ICA) preprocessing methods including symmetric eigenvalue decomposition code (eig)
  * multistart gradient descent optimizer for neural networks
  * multi-threaded (multicore CPUs) code to support parallel search
  * uses BLAS interface for matrix/vector math which is optimized for speed
  * supports comma-separated CSV ascii file import/export

Additionally, the library contains basic linear algebra and various other general computer science algorithms like radix sorting (for floating point numbers through conversion code O(N)), hermite curve interpolation and cryptography (AES, DES..), arbitrary precision numbers C++ library etc. The compiler used is GCC <https://gcc.gnu.org/> and the build process uses GNU Makefile and autoconf. The library also uses few C++11 features meaning that only the newest GCC C++ compilers are likely to work. 
## LICENSE

BSD license. Links with other BSD-style libraries (zlib, gmp and blas).

Afaik. G++ runtime exception should allow C++ code to be LGPL library instead of GPL.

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


are the primary classes and tools to look at and use. Also read HowToLearnFromData page.

## TODO

  * stacked restricted deep boltzman machines for pre-training (deep) neural networks
  * cleanup the code and remove classes that are not needed and don't belong to this library
  * improve threading code: fix known minor race conditions in parallel code
  * try to remove few direct x86 dependencies (cpuid instruction)
  * test and improve algorithms so that they work well with real-world data: MNIST handwritten digits training data (784 dimensional input data) 
  * small things: write bash autocomplete scripts for nntool and dstool


There are better free libraries available so there is no much point in developing this library much further (except from the point of enough competition which keeps OS model working). However, development of *nntool* and other command-line tools to do *machine learning using shell scripts is maybe interesting*. To support this *nntool* and *dstool* command line tools should be developed as easy to use from command line as possible.

## PLATFORMS 

The software has been developed in Linux (x86 and amd64). It compiles with MINGW/Windows compiler but crashes because of strange bugs. It has been reported to work correctly in Cygwin 32bit environment (but cygwin license is a problem). Currently there are few x86 specific instructions (CPUID) and assumptions (size of int and float etc) so only x86 and amd64/x86_64 are fully supported.

## DONATE

If you like this software and want it to be successful, please [https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=7SH2EQU7RAY82 donate money].

## CONTACT DETAILS

Tomas Ukkonen [mailto:tomas.ukkonen@iki.fi]

Previous locations of this project were SourceForge (LGPL license) and GoogleCode (BSD license) but GitHub is now (2015) the official location of this project.
