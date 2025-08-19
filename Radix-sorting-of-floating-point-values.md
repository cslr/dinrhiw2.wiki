There is (slow) radix sort algorithm implementation in Dinrhiw2. You can sort floating point numbers with it using conversion code. Example is in [src/tst/conv_test.cpp](https://github.com/cslr/dinrhiw2/blob/130825-sync/src/tst/conv_test.cpp). Algorithm is O(N*log(BITS)) when quicksort is O(N*log(N)). Radix sort with conversion code is faster than quicksort after N=5 million numbers.

Documentation of conversion code and experimental results are in [docs/radix_sort_floating_point.pdf](https://github.com/cslr/dinrhiw2/blob/130825-sync/docs/radix_sort_floating_point.pdf).

