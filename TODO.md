LIST:

* BFGS and L-BFGS code seem to SIGSEGV after apt-get update, try to figure out why.. is this bug in my code, in libraries, compiler or somewhere else.

* implement Continuous-RBM and implement DBN and from there implement deep neural networks
* also try max(0,x) non-linearity for large networks?


* make all initialization codes (LBFGS, BFGS, NNGradDescent) to use PCA-prepriming(??), THEORY: should we calculate E[g(x)] term differently?
* move improvements from LBFGS and "grad" to parallel versions and BFGS
* SCALABILITY: conffile.load() cannot load large networks
* SCALABILITY: "grad" should scale to VERY LARGE dimensions and datasets
* increase version numbers
* merge nntool and datatool
* create statically linked nntool (compress using upx) and distribute it
* create shared-libraries too and link to them as a default
* implement perfect forwarding of rvalues in linear algebra (matrix/vertex operators) in dinrhiw
* FURTHER TEST asinh(x) non-linearity. This time with time-series signals.
