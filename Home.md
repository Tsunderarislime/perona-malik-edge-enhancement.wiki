In short, this is just a forward-Euler time-stepping scheme combined with a finite difference spatial differentiation scheme.

The initial condition of the system is the image that you chose to run the algorithm on. 

For terminology, let:
- $I_{i, j}^t$ be the **intensity** of the pixel located at $(i, j)$, at time $t$. Under normal circumstances, this value should lie in the range $[0, 1]$. Note that in this Python implementation, $i$ is the vertical position and $j$ is the horizontal position. $i+1$ is south of $i$ and $j+1$ is east of $j$.
- $\lambda$ be the **time-step size** for the forward-Euler time-stepping scheme. For this to be stable, this should lie within the range $(0, 0.25]$. See [this page](Stability) to learn more about the stability of the algorithm.
- $d_D^t$ be the **difference** between the pixel located at $(i, j)$ and the cardinal direction $D$. This is also at time $t$. For example, $d_N^t$ (north) would be $I_{i-1,j}^t - I_{i, j}^t$. Under normal circumstances (intensities lie in range $[0, 1]$), this difference can only lie in the range $[-I_{i,j}^t, -I_{i,j}^t + 1]$.
- $c_D^t$ be the **scalar** for the cardinal direction $D$, at time $t$. This scalar quantity is determined by the function $g(\nabla I)$. As seen by the selection for the function $g$, this quantity lies in the range $[0, 1]$.
- $g$ be a **monotonically deceasing function** whose output lies in the range $[0, 1]$. This function $g$ takes the magnitude of the image gradient $\nabla I$ as the input.

With this terminology in mind, the updating step for the Perona-Malik equation at a pixel located at $(i, j)$, at time $t$ is:

$$I_{i,j}^{t+1} = I_{i,j}^t + \lambda(d_N^tc_N^t + d_S^tc_S^t + d_E^tc_E^t + d_W^tc_W^t)$$

Do this for every pixel in your image to complete one iteration of the Perona-Malik algorithm.