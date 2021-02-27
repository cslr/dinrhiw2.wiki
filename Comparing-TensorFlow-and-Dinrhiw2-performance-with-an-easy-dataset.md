![TensorFlow logo](https://cdn1.vox-cdn.com/thumbor/fahJtrrcUz-E_bsvhvnJe_Cj1cc=/115x0:865x500/1280x854/cdn0.vox-cdn.com/uploads/chorus_image/image/49803501/tensorflow.0.0.jpg)There is comparision of learning results between TensorFlow and Dinrhiw2. Scripts `tensorflow_diabetes.py` and `test_diabetes.sh` in `tools` directory train to learn if person have diabetes. The network is 10 layer residual neural network with ReLU (TensorFlow) or leaky ReLU (Dinrhiw2) non-linearities.

Dataset used is PIMA Diabetes public domain dataset available from Kaggle [site](https://www.kaggle.com/uciml/pima-indians-diabetes-database).

## Results:

* Tensorflow and Dinrhiw2 can be used to overfit to data. In this case they give similar results. Mean squared error is `0.0020` (TensorFlow) and `0.0018` (Dinrhiw2, much longer search time). However, TensorFlow uses Adam optimizer instead of gradient descent which converges to optimum much faster. TensorFlow also finds much smaller overfitting errors (`10e-6`) when more epochs are used.

* When using validation dataset Dinrhiw2 (requires source code modification to get this number) finds the best validation error `0.0696` and TensorFlow cannot really find good validation error and gives `0.180` after the first epoch.

Tomas Ukkonen [<tomas.ukkonen@iki.fi>](mailto:tomas.ukkonen@iki.fi)