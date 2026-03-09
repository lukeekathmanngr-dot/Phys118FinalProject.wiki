Here is our epic AI generated class logo:
<img width="1024" height="1024" alt="Course Logo" src="https://github.com/user-attachments/assets/5ddd89bc-19d8-4985-b5b4-45fa662517fb" />

INITIAL TITLE/ABSTRACT:

Title: Divergence Cleaning For Global Heliosphere Simulations: GLM-MHD (Generalized Lagrange Multiplier) Formulation.

 

Abstract: One of the most fundamental equations in electromagnetism, the zero divergence of magnetic fields, has many important physical implications for magnetic structure and forces, ensuring the absence of magnetic monopoles. Throughout the universe, including plasmas, this condition for magnetic fields is always met. However, truncation errors from numerical approximation and discretization of space can result in non-zero divergence. Maintaining the zero divergence condition for magnetic fields is essential to ensuring physically accurate magnetic topologies, forces, and evolution in plasma simulations. 

 

In the MHD plasma regime, different methods can be used to control the magnetic divergence. Constrained transport, discretizing line averaged E on cell edges and face averaged B on cell faces while keeping hydrodynamic variables as cell-centered volume averages ensures the magnetic divergence is zero throughout a simulation given the initial magnetic divergence is zero. However, cases can arise where it is not possible to ensure zero magnetic divergence initially, for example, when a vector potential field can not be easily constructed for a given initial magnetic field. 

 

Divergence cleaning methods do not prevent magnetic divergence but instead act to quickly damp/transport/fix these after they occurred in a timestep. The GLM-MHD formulation introduces an additional scalar field (Lagrange multiplier) which couples the divergence constraint to the MHD equations. Using Athena++, a popular astrophysical MHD code package, we will show inaccuracies that can result from non-zero magnetic divergence, along with how to implement a Dedner cleaning scheme (and the resulting improvements from correctly implementing this scheme)  in the context of global heliosphere simulations.