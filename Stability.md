There is one parameter in the Perona-Malik equation which determines the stability of the algorithm, which is $\lambda$. The algorithm is stable when $\lambda \in (0, 0.25]$. To understand the stability of the algorithm, we can inspect the worst-case scenario for the updating step. Reminder that the updating step in the Perona-Malik equation is:

$$I_{i,j}^{t+1} = I_{i,j}^t + \lambda(d_N^tc_N^t + d_S^tc_S^t + d_E^tc_E^t + d_W^tc_W^t)$$

To inspect the worst-case scenario, we look at the **largest possible change** in the updating step. For starters, we will assume that the scalar quantities $c_N = c_S = c_E = c_W = 1$, which is the largest value that these can be. This can be achieve by assigning the constant $K$ a very large value. Now to look at two cases of extreme values for the differences $d_D$.

### Minimum Value
Here, $d_N = d_S = d_E = d_W = -I_{i,j}^t$. This would be as if every adjacent pixel had an intensity of 0. So their differences are the minimum possible value. Plug this into the equation to get:

$$I_{i,j}^{t+1} = I_{i,j}^t + \lambda(-I_{i,j}^t - I_{i,j}^t - I_{i,j}^t - I_{i,j}^t)$$
$$I_{i,j}^{t+1} = I_{i,j}^t - 4\lambda I_{i,j}^t$$
$$I_{i,j}^{t+1} = I_{i,j}^t(1 - 4\lambda)$$

### Maximum Value
Here, $d_N = d_S = d_E = d_W = 1 - I_{i,j}^t$. This would be as if every adjacent pixel had an intensity of 1. So their differences are the maximum possible value. Plug this into the equation to get:

$$I_{i,j}^{t+1} = I_{i,j}^t + \lambda(1 - I_{i,j}^t + 1 - I_{i,j}^t + 1 - I_{i,j}^t+ 1 - I_{i,j}^t)$$
$$I_{i,j}^{t+1} = I_{i,j}^t - 4\lambda I_{i,j}^t + 4\lambda$$
$$I_{i,j}^{t+1} = I_{i,j}^t(1 - 4\lambda) + 4\lambda$$

### Geometric Analysis of Stability
Let $I_{i,j}^{t+1} = I_{i,j}^t(1 - 4\lambda)$ be $y = x(1 - 4\lambda)$ and $I_{i,j}^{t+1} = I_{i,j}^t(1 - 4\lambda) + 4\lambda$ be $y = x(1 - 4\lambda) + 4\lambda$. Basically, plot these lines with $I_{i,j}^{t+1}$ as the y-axis and $I_{i,j}^t$ as the x-axis. We can visualize every possible value of $I_{i,j}^{t+1}$ for a given $I_{i,j}^t \in [0, 1]$.

![015](https://github.com/user-attachments/assets/257e26c8-6e77-4cb6-9ea2-3a2672f0e595)
![035](https://github.com/user-attachments/assets/0229d80e-8ca7-4fbe-a482-db4e523aad5d)

The graph on the left is when $\lambda = 0.15$. The graph on the right is when $\lambda = 0.35$.

With these graphs, the red line above represents the maximum possible value of $I_{i,j}^{t+1}$ for a given $I_{i,j}^t$. The green line represents the minimum possible value of $I_{i,j}^{t+1}$ for a given $I_{i,j}^t$. For the method to be stable, the red region bounded by these lines must stay within the black box.

**In short, for the algorithm to be stable, $I_{i,j}^{t+1} \in [0, 1]$, for every possible $I_{i,j}^t \in [0, 1]$**.

Incidentally, when $\lambda = 0.25$, the red region is exactly the black box. This is why the region of stability for $\lambda$ is $(0, 0.25]$, rather than $(0, 0.25)$.

![025](https://github.com/user-attachments/assets/7529a698-d95f-4862-a2dd-9168d8ccab7f)

So when $\lambda > 0.25$, what happens is that the value of $I_{i,j}^{t+1}$ is no longer bound to $[0, 1]$. This effectively "extends" the red region infinitely. The pixel intensities go from $[0, 1]$ to $(-\infty, \infty)$. Below, I illustrated an example of how a pixel's intensity might behave when using $\lambda = 0.35$:

![divergence_fill](https://github.com/user-attachments/assets/1f3e9480-6953-4f4e-99c9-36c7302b2f22)

1. $I_{i,j}^0 = 0.41$, so the possible values for $I_{i,j}^1$ may lie in the range $[-0.16, 1.23]$. Suppose we are unlucky and $I_{i,j}^1 = -0.15$.
2. $I_{i,j}^1 = -0.15$, so the possible values for $I_{i,j}^2$ may lie in the range $[0.06, 1.45]$. Suppose we get lucky and $I_{i,j}^2 = 0.90$.
3. $I_{i,j}^2 = 0.90$, so the possible values for $I_{i,j}^3$ may lie in the range $[-0.35, 1.03]$. Suppose we get unlucky and $I_{i,j}^3 = -0.33$.
4. $I_{i,j}^3 = -0.33$, so the possible values for $I_{i,j}^4$ may lie in the range $[0.14, 1.54]$. Suppose we get **really** unlucky and $I_{i,j}^4 = 1.50$.

I stopped at $I_{i,j}^4 = 1.50$, but notice how a pixel's intensity can very quickly spiral out of the intended range of $[0, 1]$ when the value of $\lambda > 0.25$.

### Example of Using an Unstable Time-step Size
Finally, we can run the algorithm with a $\lambda > 0.25$ to see what happens when our time-step size $\lambda$ lies outside the region of stability. The following parameters are used to generate the example seen below:
- $N = 200$
- $\lambda = 0.26$ **<-- not stable!!!**
- $K = 0.25$
- $g = e^{-(\frac{\nabla I}{K})^2}$

https://github.com/user-attachments/assets/a964288a-e6c7-45e3-b42f-d9bf9e5728f7

As can be seen, even a time-step size $\lambda$ that is outside the region of stablity by 0.01 can exhibit unstable behaviour. 
