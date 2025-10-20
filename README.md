# FEM-DL-Approach
# 2D FEM Analysis with Pix2Pix GAN: A Senior Project

This repository documents my senior graduation project, which explores the application of Generative Adversarial Networks (GANs) to Finite Element Method (FEM) analysis. The project focuses on approximating simulation results for 2D metal plates using a Pix2Pix GAN architecture.

The fundamental investigation here is whether a deep learning model can effectively learn the complex physics inherent in FEM simulations and serve as a rapid-prediction alternative. The model's architecture is composed of:

*   A **U-NET based generator**, which is trained to perform an image-to-image translation from the problem's boundary conditions to the final FEM stress/strain distribution.
*   A **PatchGAN discriminator**, which evaluates the authenticity of the generator's output by classifying patches of the output image as real or fake. This pushes the generator to create highly realistic and accurate results.

The `code.ipynb` notebook contains the complete implementation, from data processing to the definition, training, and evaluation of the Pix2Pix model.

### How to Run It

To execute this project, you'll need Python and the core deep learning libraries.

1.  Clone this repository.
2.  Install the necessary packages: `pip install tensorflow numpy matplotlib`
3.  Open `code.ipynb` in a Jupyter environment and run the cells.

This project was a challenging yet rewarding dive into the intersection of deep learning and structural mechanics, demonstrating the potential for GANs to accelerate complex engineering simulations. Feel free to explore the notebook and build upon it.
