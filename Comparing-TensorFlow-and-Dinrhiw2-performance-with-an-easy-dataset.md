There is comparision of learning results between TensorFlow and Dinrhiw2. Scripts `tensorflow_diabetes.py` and `test_diabetes.sh` in `tools` directory to train to learn if person have diabetes. The network is 10 layer residual neural network with ReLU (TensorFlow) or leaky ReLU (Dinrhiw2) non-linearities.

![TensorFlow logo](https://github.com/cslr/dinrhiw2/raw/RBM_test/docs/tensorflow.jpg) 

Dataset used is PIMA Diabetes public domain dataset available from Kaggle [site](https://www.kaggle.com/uciml/pima-indians-diabetes-database).

## Results:

* Tensorflow and Dinrhiw2 can be used to overfit to data. In this case they give similar results. Mean squared error is `0.0020` (TensorFlow) and `0.0018` (Dinrhiw2, much longer search time). However, TensorFlow uses Adam optimizer instead of gradient descent which converges to optimum much faster. TensorFlow also finds much smaller overfitting errors (`10e-6`) when more epochs are used.

* When using validation dataset Dinrhiw2 (requires source code modification to get this number) finds the best validation error `0.0696` and TensorFlow cannot really find good validation error and gives `0.180` after the first epoch and worse results in later epochs (overfits).

Tomas Ukkonen [<tomas.ukkonen@iki.fi>](mailto:tomas.ukkonen@iki.fi)