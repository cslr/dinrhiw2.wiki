There is currently bug(s) in GCC (tested GCC 9.x,10.x,11.x) which cause testcase of t-SNE code to fail on Linux and on MSYS2/Windows.

The fix is to edit configure.ac and replace -O3 optimization flag with -O2. If you enable more optimizations with -O3 the bug occurs and code in src/neuralnetowork/TSNE.cpp fails.

