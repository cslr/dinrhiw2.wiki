The public repository is seldomly updated from a private repo where active development happens. 

* RBM code doesn't seem to work properly in complex cases.
* there is low-quality old code which doesn't work very well or don't belong to this project, cryptographic code should be probably moved to another repo/project.
* compiles code with "-O3" instead of "-O2". "-O3" breaks some code (implies -ffast-math => no NaN checks) so it can cause problems.

