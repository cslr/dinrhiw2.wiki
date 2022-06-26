Dinrhiw2 has two different deep learning algorithms:

* automatic residual neural network (enable it using `nn.setResidual(true)` in code) with leaky ReLU non-linearity (`whiteice::nnetwork< whiteice::math::blas_real<double> >::rectifier`). The implementation gives perfect results in 20 layer neural network with a simple test problem. At 40 layers results are still mostly correct but starts deteriorating. Example script (nntool) is in `tools/test_data_residual.sh`. (You need to have same width neural net layers to have residual net)
* experimental stacked RBM code which currently does not work very well (see script `test_data3_deep.sh`)

## Deep residual learning

Residual neural networks are enabled automatically in neural network computation and gradient calculation code. Residual neural network enables forward skips over every two layers (in even numbered layers, layers are numbered from zero). It is required that the number of neurons between layers is same so no information is lost.

Nntool's neural network architecture is INPUTDIM-20-20-20-20-20-..-20-20-OUTPUTDIM. The same number of neurons in middle layers activates jumps over every two layers so algorithm's calculates residuals to modify results from the previous layer. Commands needed to run deep feedforward code in **nntool**:

    cd dinrhiw2
    ./build.sh
    (CC=gcc-9 CXX=g++-9 ./configure && make all)
    sudo make install
    cd tools
    make
    sudo make install
    ./test_data_residual.sh

Read the `test_data_residual.sh` script for example how to setup dense deep layers using architecture with same number of neurons. Because skip connections only calculate between even numbered layers using two layer skip, then middle layer can have much higher dimension making it possible to learn more complex functions INPUT-HIGH-LOW-HIGH-LOW-HIGH-LOW-..OUTPUT.

## Stacked RBM

Some kind of support for deep learning and autoencoders through stacked RBMs

First compile dinrhiw2 and its tools as instructed elsewhere in this wiki. Then go to tools **tools** directory.

There is a script `test_data3_deep.sh` that shows how to use **nntool** to enable stacked RBMs. Currently, non-deep training gets sometimes slightly better results than stacked RBMs prelearning.
