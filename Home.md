# Welcome to the astr5470_nbody wiki!

This project was developed as part of the ASTR 5470 course on Computational Astrophysics, taught by Professor Shane Davis at the University of Virginia. This wiki provides the documentation for the code. 

## N-body simulations

In N-body simulations, each particle's motion is subject to the combined forces from all other particles. For each particle $i$, the resultant acceleration due to forces exerted by the rest of $N-1$ particles is given by equation 1:

$`\ddot{\textbf{r}}_i = \sum_{j \neq i} \frac{G m_j (\textbf{r}_i - \textbf{r}_j)}{(\textbf{r}_i - \textbf{r}_j)^3}`$

As we can see in equation 1, one of the first challenges in N-body simulations is the number of calculations required.  For the completion of each time step, there will have to be updates of positions and accelerations for all the particles. The computational complexity for a fixed number of time steps will scale as $`N(N-1) \approx N^2`$ with the number of particles $`N`$. For this purpose, algorithms called N-body integrators have been developed to integrate the motion of particles under their mutual gravitational influence. These integrators employ different numerical methods such as verlet, Euler, leapfrog and Runge-Kutta algorithms in order to solve the set of  $`N`$ equations 1. N-body integrators have to deal with many possible issues. First of all, they need to ensure that the total energy and momentum of the system are conserved for conservative systems without energy dissipation. In practice, there will be errors due to
two reasons: the specific nature of the step-wise numerical method used, and the finite precision of floating-point numbers on a computer. The most optimal integrator will follow the Brouwer’s law which states that the accumulated errors will behave like a Random walk (Rein 2017). Moreover, the numerical integrations need to be time reversal-invariant which means that the time-reversed trajectory should retrace the original trajectory. The time-reversed trajectory is obtained by backward integration from the final state to the initial state (Musielak & Quarles 2014). Similarly, the choice of time-stepping needs to be appropriate for the problem. The length of the time step, and whether the time steps are fixed or variable have important consequences for the speed and accuracy of the integration. Some integrators employ adaptive time-stepping which uses the information about current time step and error estimates to
decide the next time step. 
## Hermite scheme

Hermite scheme is a high order scheme often used for N-body integration of star clusters (Makino, 1992). In the Hermite scheme, accelerations $`\textbf{a}_0`$ are calculated by equation 1, and their derivatives are calculated by equation 2:

$`\dot{\textbf{a}}_0 = \sum_{j \neq i} G m_j \left[ \frac{\textbf{V}_{ij}}{R_{ij}^3} - 3 \frac{\textbf{V}_{ij} \cdot \textbf{R}_{ij}}{R_{ij}^5} \right]`$

where, $`G`$ is the universal gravitational constant, $`\textbf{R}_{ij} = \textbf{r}_i − \textbf{r}_j`$ , $`\textbf{V}_{ij} = \textbf{v}_i − \textbf{v}_j`$ , $`R_{ij} = |\textbf{R}_{ij}|`$ and  $`V_{ij} = |\textbf{V}_{ij}|`$. Then, we make a first low-order prediction for the position and velocity of the particle $`i`$ at time $`t = t_1 = t_0 +\Delta t`$, where $`\Delta t`$ is the time step, given by equation 3:

$`\textbf{x}_p (t) = \frac{1}{6} (t-t_0)^3 \dot{\textbf{a}}_0 + \frac{1}{2} (t-t_0)^2 \textbf{a}_0 + (t-t_0) \textbf{v} + \textbf{x} `$
 
$`\textbf{v}_p (t) = \frac{1}{2} (t-t_0)^2 \dot{\textbf{a}}_0 + (t-t_0) \textbf{a}_0  +  \textbf{v} `$

where subscript $`p`$ denotes that these are predictions. Next, we use these new predicted positions to calculate accelerations and their derivatives for all of the particles at time $`t=t_1`$, denoted by $`\textbf{a}_1`$ and $`\dot{\textbf{a}}_1`$ using equations 2 and 3. We use the previous and new values for accelerations and derivatives to obtain their higher order derivatives by following equations 4:

$`\frac{1}{2} a^{(2)} = -3 \frac{\textbf{a}_0 - \textbf{a}_1}{(t-t_0)^2} + \frac{2\dot{\textbf{a}}_0 + \dot{\textbf{a}_1}} {(t-t_0)} `$

$`\frac{1}{6} a^{(3)} = 2 \frac{\textbf{a}_0 - \textbf{a}_1}{(t-t_0)^3} + \frac{\dot{\textbf{a}}_0 + \dot{\textbf{a}_1}} {(t-t_0)^2} `$

Finally, in Hermite integration scheme, we finish the timestep by correcting the lower order prediction for the positions and velocities to a higher order, equation 5:

$`\textbf{x} (t) = \textbf{x}_p (t) + \frac{1}{24} (t-t_0)^4 \textbf{a}^{(2)}_0 + \frac{1}{120} (t-t_0)^5 \textbf{a}^{(3)}_0 `$
 
$`\textbf{v} (t) = \textbf{v}_p (t) + \frac{1}{6} (t-t_0)^3 \textbf{a}^{(2)}_0 + \frac{1}{24} (t-t_0)^4 \textbf{a}^{(3)}_0 `$

## Tests

The first test checks the time reversal (a)symmetry of the N-body integrators implemented in this code. Time reversible means the forward and backward integrations of the orbit would trace the same points, but in reverse. The integrator `leapfrog` is time-reversible whereas `rk4`, `hermite` and `euler` are not time-reversible. 

The second test checks whether the saved orbits match the simulated orbits.

The third test checks whether the total energy of the system is conserved. 

User can run the tests by executing `python3 tests.py` in the folder of the repository. 


## Code Setup and Further Developments

The `nbody.py` file is the central script that the user calls to run the program. It calls functions from `setup.py` which read the input parameters and run the integration using integrations defined in `integrators.py`. The output functions are located in `outputs.py`. Further developments to the code will include implementation of moons around the planets, application to stellar associations (`N ~ 100`) using the `hermite` integrator, and making the code faster using parallelization.  