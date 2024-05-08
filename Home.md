Welcome to the astr5470_nbody wiki!

## N-body simulations

In N-body simulations, each particle's motion is subject to the combined forces from all other particles. For each particle $i$, the resultant acceleration due to forces exerted by the rest of $N-1$ particles is given by equation 1:

$$`\dot{\dot{\textbf{r}}_i} = \sum_{j \neq i} \frac{G m_j (\textbf{r}_i - \textbf{r}_j)}{(\textbf{r}_i - \textbf{r}_j)^3}`$$

## Hermite scheme

Hermite scheme is a high order scheme often used for N-body integration of star clusters (Makino, 1992). In the Hermite scheme, accelerations $`\textbf{a}_0`$ are calculated by equation 1, and their derivatives are calculated by:
$$
    \dot{\textbf{a}}_0 = \sum_{j \neq i} G m_j \left[ \frac{\textbf{V}_{ij}}{R_{ij}^3} - 3 \frac{\textbf{V}_{ij} \cdot \textbf{R}_{ij}}{R_{ij}^5} \right]
$$
where, $G$ is the universal gravitational constant, $\textbf{R}_{ij} = \textbf{r}_i − \textbf{r}_j$ , $\textbf{V}_{ij} = \textbf{v}_i − \textbf{v}_j$ , $R_{ij} = |\textbf{R}_{ij}|$ and  $V_{ij} = |\textbf{V}_{ij}|$. Then, we make a first low-order prediction for the position and velocity of the particle $i$ at time $t = t_1 = t_0 +\Delta t$, where $\Delta t$ is the time step, given by
\begin{eqnarray}
    &\textbf{x}_p (t) = \frac{1}{6} (t-t_0)^3 \dot{\textbf{a}}_0 + \frac{1}{2} (t-t_0)^2 \textbf{a}_0 + (t-t_0) \textbf{v} + \textbf{x} \nonumber \\ 
    &\textbf{v}_p (t) = \frac{1}{2} (t-t_0)^2 \dot{\textbf{a}}_0 + (t-t_0) \textbf{a}_0  +  \textbf{v}
    \label{eqn:firstorderprediction}
\end{eqnarray}
where subscript p denotes that these are predictions. Next, we use these new predicted positions to calculate accelerations and their derivatives for all of the particles at time $t=t_1$, denoted by $\textbf{a}_1$ and $\dot{\textbf{a}}_1$ using equations \ref{eqn:acceleration} and \ref{eqn:acceleration_derivative}. We use the previous and new values for accelerations and derivatives to obtain their higher order derivatives by following equations,
\begin{eqnarray}
    \frac{1}{2} a^{(2)} &= -3 \frac{\textbf{a}_0 - \textbf{a}_1}{(t-t_0)^2} + \frac{2\dot{\textbf{a}}_0 + \dot{\textbf{a}_1}} {(t-t_0)} \nonumber \\ 
     \frac{1}{6} a^{(3)} &= 2 \frac{\textbf{a}_0 - \textbf{a}_1}{(t-t_0)^3} + \frac{\dot{\textbf{a}}_0 + \dot{\textbf{a}_1}} {(t-t_0)^2}
    \label{eqn:firstorderprediction}
\end{eqnarray}

Finally, in Hermite integration scheme, we finish the timestep by correcting the lower order prediction for the positions and velocities to a higher order:
\begin{eqnarray}
    &\textbf{x} (t) = \textbf{x}_p (t) + \frac{1}{24} (t-t_0)^4 \textbf{a}^{(2)}_0 + \frac{1}{120} (t-t_0)^5 \textbf{a}^{(3)}_0 \nonumber \\ 
    &\textbf{v} (t) = \textbf{v}_p (t) + \frac{1}{6} (t-t_0)^3 \textbf{a}^{(2)}_0 + \frac{1}{24} (t-t_0)^4 \textbf{a}^{(3)}_0 
    \label{eqn:higherordercorrection}
\end{eqnarray}