Generic OpenBLAS must be compiled from source code. Because dinrhiw is using OpenMP edit Makefile.rule and set the following variables:

    DYNAMIC_ARCH=1
    BINARY=64
    USE_OPENMP=1
    FCOMMON_OPT=-fopenmp

Then compile library with the command "make NUM_THREADS=256" to have enough internal buffers for max 256-core system. However, because dinrhiw2 and most applications that use it are already multithreaded. Add the following lines to application code to disable OpenBLAS internal threading on Windows (on Linux OpenBLAS just magically seem to work):

    #ifdef OPENBLAS
    #ifdef WINOS
    openblas_set_num_threads(1);
    #endif
    #endif

TODO: is openblas_set_num_threads(1) really needed if NUM_THREADS=256 is large enough?

Above still leads to "BLAS: Program is Terminated. Because you tried to allocate too many memory regions." to problem but not immediately. I will try to set FCOMMON_OPT to default one: 

    FCOMMON_OPT=-frecursive

