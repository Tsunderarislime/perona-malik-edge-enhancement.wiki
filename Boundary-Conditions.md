## Dirichlet
In this case, Dirichlet boundary conditions mean that the intensities of the pixels on the boundaries are equal to 0. Visually, this would appear as a 1 pixel black border around the image. Note that this on its own will cause artifacts to occur on later iterations. See below under the Neumann section to see this phenomenon.

## Neumann
In this case, Neumann boundary conditions mean that the magnitude of the image gradient on the boundaries are equal to 0. This boundary condition removes the artifacting from the Dirichlet boundary conditions. The following parameters are used to generate the example seen below:
- $N = 100$
- $\lambda = 0.05$
- $K = 0.25$
- $g = e^{-(\frac{\nabla I}{K})^2}$

![artifact](https://github.com/user-attachments/assets/a3bf5a79-0879-4d77-933a-6db9c6119814)

The images in the top half use both Dirichlet and Neumann boundary conditions. The images in the bottom half only use Dirichlet boundary conditions. With the zoomed in images on the right half, we can see that the black border appears to "seep" into the image when no Neumann boundary conditions are enforced.