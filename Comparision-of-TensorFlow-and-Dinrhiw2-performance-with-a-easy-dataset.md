There is comparision of learning results between TensorFlow and Dinrhiw2. Scripts `tensorflow_diabetes.py` and `test_diabetes.sh` in `tools` directory train to learn if person have diabetes. The network is 10 layer residual neural network with ReLU (TensorFlow) or leaky ReLU (Dinrhiw2) non-linearities.

Dataset used is PIMA Diabetes public domain dataset available from Kaggle [site](https://www.kaggle.com/uciml/pima-indians-diabetes-database).

## Results:

* Tensorflow and Dinrhiw2 can be used to overfit to data. In this case they give same results mean squared error 0.0020 (TensorFlow) and 0.0018 (Dinrhiw2). However, TensorFlow uses Adam optimizer instead of gradient descent which converges to optimum much faster (or the code runs faster).

* When using validation dataset Dinrhiw2 (requires source code modification to get this number) finds the best validation error 0.0696 and TensorFlow cannot really find good validation error and gives 0.180 after the first epoch.