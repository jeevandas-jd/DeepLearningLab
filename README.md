# DL-S7

# Qn

1. consider a dataset and apply batch gd stochastic and mini bacth(batch size 64) and measure the execution time no parameter updates final loss and based on your observation identify the most suitable optimizer for large scale dataset

2. implement a SIMPLE nn TO classify handwritten digits from mnist dataset
perform the following
a. load and preprpcess dataset
design nn with input layer 1 hidden layer using Re Lu activation fn
output layer ( 10 neurons , SoftMax fn )
train the model separately using SGD with momentum adagrad RMS prop and Adam
keep all the hyperparameter same except the optimiser
compare training accuracy validation accuracy training loss and validation loss
plot acc vs epoch loss vs epoch
identify which optimiser converges fastest and justify your answer as comment in the code

3. Implement a Generative Adversarial Network (GAN) using TensorFlow/Keras to generate handwritten digit images from the MNIST dataset.

include

Loading and preprocessing the MNIST dataset

Designing the Generator network.

Designing the Discriminator network

Training the GAN for a specified number of epochs.

Generating and displaying at least 16 synthetic handwritten digit images.

Expected Output

Trained GAN model.
Generated handwritten digits.
Loss values of Generator and Discriminator.
Plot the Generator loss.
Plot the Discriminator loss.


4. Implement a Denoising Autoencoder for removing noise from images.

Load the MNIST dataset.
Add random Gaussian noise to the training and testing images.
Construct an Autoencoder with an appropriate encoder and decoder.
Train the model using:
Noisy images as input
Original clean images as target
Display three sets of images:
Original image
Noisy image
Reconstructed/denoised image
Compare the reconstruction quality.

Expected output should be :
The trained Autoencoder should remove a significant amount of noise while preserving the digit structure.

