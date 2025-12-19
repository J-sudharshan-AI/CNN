CNN (Convolutional Neural Network)

This project demonstrates the implementation of a Convolutional Neural Network (CNN) 
for image classification using TensorFlow and Keras.

A CNN is a type of deep learning model that is mainly used for processing image data.
Unlike traditional neural networks, CNNs automatically learn important features from
images such as edges, shapes, textures, and patterns.

How CNN Works:
1. Convolution Layer:
   - Applies filters (kernels) to the input image
   - Extracts features like edges and textures

2. Activation Function (ReLU):
   - Introduces non-linearity
   - Helps the model learn complex patterns

3. Pooling Layer:
   - Reduces image size
   - Keeps important features and reduces computation

4. Flatten Layer:
   - Converts 2D feature maps into a 1D vector

5. Dense (Fully Connected) Layers:
   - Performs final classification
   - Outputs prediction probabilities

Project Details:
- Input image size: 128 x 128
- Model type: Sequential CNN
- Optimizer: Adam
- Loss function: Binary/Categorical Crossentropy
- Accuracy achieved: ~76–84% (after tuning epochs)

Tools and Technologies Used:
- Python 3.10
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- VS Code

This project helps in understanding how CNNs are built, trained, and evaluated
for image classification tasks.