### Dedner Magnetic Divergence Cleaning for Global MHD Heliosphere Simulations

Final project for Dartmouth Phys 118 computational plasma dynamics course.

## **Abstract** 
Throughout the universe, including in plasmas, magnetic fields always fundamentally obey Maxwell's zero divergence condition. However, in plasma simulations, errors from truncation and discretization of space can result in non-zero magnetic divergence. Maintaining the zero magnetic divergence condition is essential to ensure physically accurate magnetic topologies, forces, and evolution in plasma simulations. 

In the MHD plasma regime, different methods can be used to control the magnetic divergence. Constrained transport ensures the magnetic divergence is zero throughout a simulation given the initial magnetic divergence is zero, preventing magnetic divergence from accumulating. However, cases arise where it is not possible to initially ensure zero magnetic divergence, for example, when a vector potential can not be constructed for a given initial magnetic field configuration. 

Divergence cleaning methods do not prevent magnetic divergence from accumulating but instead act to quickly mitigate these errors after they occur. The Generalized Lagrange Multiplier MHD formulation introduces an additional scalar field (Lagrange multiplier) which couples the magnetic divergence constraint to the induction equation. The Dedner cleaning method evolves the scalar field using a hyperbolic and parabolic term, allowing divergence errors to be damped and transported from the simulation domain. Using Athena++, a popular astrophysical MHD code package, we will show inaccuracies that can result from non-zero initial magnetic divergence in a constrained transport scheme, along with improvements that arise when implementing Dedner cleaning in the context of global heliosphere simulations. Specifically, different values for the hyperbolic and parabolic coefficients are tested to find the most physically accurate configuration.

## **Dartmouth Heliosphere and Astrosphere Group** 
If you are interested in our research, our group site can be found here, headed by Prof. Hans Mueller: https://heliosphere.host.dartmouth.edu/

Here is a recent simulation highlight from our work in progress magnetized heliosphere simulation (charge exchange not yet included). The plot show plasma temperature contours.

Without interstellar magnetic field:
<img width="1400" alt="T (2)" src="https://github.com/user-attachments/assets/754d29dc-acde-4227-95ea-d349c56a785e" />


With interstellar magnetic field:
<img width="1400" alt="TISMB (2)" src="https://github.com/user-attachments/assets/42a31c3d-3c96-479a-9498-6bce95408a4f" />




