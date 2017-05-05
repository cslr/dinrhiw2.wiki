Dinrhiw is a library containing complex mathematical algorithms so debugging it can be challenging. 

Firstly, when running the configure script there is _--enable-cppdebug_ command line switch to enable libstdc++ librrary's internal debugging which checks for things like out of bounds vector accesses and enables similar checks when using library's matrix and vertex classes.

Secondly, there are small testcases testing different algorithms in dinrhiw called _testsuite_s in each source code directory of dinrhiw. Some of these tests are automatic and other require human intepretation to see that results are correct.

Thirdly, there is internal logging mechanism within library that is used by quite many classes. It is enabled by setting output log file using _whiteice::logging.setOutputFile()_ function.

Finally, there are Linux tools like _valgrind_ that can be used in testcases to notice illegal memory accesses, profiling tools like _sysprof_ that can be used to collect execution time statistics and also good old _gdb_ debugger which can be used to see where program crashes happen.
