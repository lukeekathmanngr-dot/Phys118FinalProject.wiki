## Stability Limits

In Godunov type finite volume schemes, the time step must be sufficiently small compared to the grid spacing. Since each cell interface solves its own, local, independent Riemann problem, it only "sees" information from the adjacent two cells. This means the resulting Riemann solution and its waves/characteristics should stay local to the adjacent cells during the timestep because the local Riemann problem is only defined within this local domain. If we tried to push the information from the local Riemann problem into other cells, this is physically inconsistent because our Riemann problem was not fed information about these other cells, creating instabilities. This can be visualized using the graphic below.

<div style="text-align: center;">
<img width="603" height="170" alt="Screenshot 2026-03-15 201304" src="https://github.com/user-attachments/assets/8c984bf9-69bb-4992-9973-d37de52b6a8d" />
   <p style="margin-top: -1px;"><sub>https://www.ita.uni-heidelberg.de/~dullemond/lectures/num_fluid_2009/Chapter_6.pdf</sub></p>
</div>

This timestep constraint is typically expressed as $\Delta t_{max} \leq C \frac{\Delta x}{|v| + \lambda_{max}}$, where C is the CFL number, $\Delta x$ the smallest grid spacing, v is the fluid velocity, and \lambda_{max} the fastest wave speed on the simulation domain. What this means is that the timestep is restricted to the time it takes for the fastest wave to move ONE grid cell to the left/right, ensuring information from characteristics of local Riemann problems only affect the local domain in which the information was fed from. The CFL can further restrict this in 3D, requiring C to be at least 0.5!

## Resolution Constraints

The heliosphere is a massive system spanning over hundreds to thousands of AU. Because of this, we are greatly limited in our resolution in order to keep computational time realistic. This limitation makes MHD essentially required for a simulation seeking to capture the extreme length and timescales of the heliosphere. However, adaptative and mesh refinement can help these resolution constraints by increasing the resolution in a region either set by the user (static) or in a region with a triggered refinement condition (adaptative, typically based on gradients). While these help resolve high resolution fluid phenomena, **we are unable to capture any kinetic effects because of the need to use a reduced ideal MHD model for computational efficiency**. Luckily, Dedner cleaning can be effect in MHD simulations without extremely fine resolution, meaning the resolution constraints affect the types of observable physics and not the utility of our cleaning mechanism

> Resolution constraints in global heliosphere models force us to lose kinetic information in exchange for computational efficiency. Luckily however, Dedner cleaning can still be used effectively in the MHD regime without extremely fine resolution.

## Scaling Challenges, Model Breakdown

As previously discussed, one of the biggest challenges with global heliosphere simulations is dealing with the massive time and length scales of the heliosphere: hundreds of years, hundreds of AU. These large scales require the used of ideal MHD. This makes retaining kinetic information extremely difficult and computationally expensive, though some models use a hybrid scheme near shocks or other interesting phenomena. This scaling challenge also forces the use of Dedner cleaning or a similar cleaning mechanism to control large divergence errors that arise specifically in MHD simulations. 

The Dedner cleaning implementation used for the ideal MHD equations (updating after a finite volume update as a operator split source term) is simple and effective. However, there is non-zero energy and momentum associated with the magnetic divergence waves created by the Dedner scheme. In our implementation, the GLM-MHD formulation, the energy and momentum MHD equations are unmodified. This technically makes the GLM-MHD system non-conservative because these quantities associated with the divergence waves are NOT accounted for self-consistently in the coupled energy and momentum equations. A slightly modified form of the GLM-MHD system, the EGLM-MHD (extended GLM-MHD) accounts for the energy and momentum in these waves self consistently by building the MHD conservation laws using the modified induction equation directly, leaving the modified hyperbolic system:

<div style="text-align: center;">
  <img width="594" height="284" alt="Screenshot 2026-03-15 182352" src="https://github.com/user-attachments/assets/abad83c2-0bd0-4183-ae64-9ae3ff879d84" />
   <p style="margin-top: -1px;"><sub>https://www.sciencedirect.com/science/article/pii/S002199910196961X</sub></p>
</div>

However, if $\nabla \cdot B$ and $\nabla \psi$ are assumed to be small, these additional source terms can be considered unimportant. Thus, while the EGLM-MHD system of equations is fully conservative and more accurate, its contributions over the GLM-MHD formulation in global heliosphere simulations is typically deemed unimportant. However, implementing the EGLM-MHD system in Athena++ for our system could be worthwhile as it is more physically accurate and does not require much more effort. 

> The large time and length scales needed in global heliosphere simulations result in a major scaling challenge, requiring small scale kinetic information to lost. As previously noticed, this forces the use of MHD. When implementing the GLM-MHD Dedner cleaning, the system is technically no longer conservative as the momentum and energy associated with magnetic divergence waves are not accounted for in the momentum energy equations. However, their contribution is typically deemed unimportant in global heliosphere simulations, but could result in greater physical accuracy, specifically regarding the energy equation!

## Computational Cost

Global heliosphere simulations tend to be very expensive, even when using a reduced ideal MHD model due to the system's extreme length and time scales. While the base simulation grid can be relatively coarse, very high resolution is desired near the inner radial boundary condition (ensure smooth spherical outflow in Cartesian coordinates) and near sharp gradients (high resolution shock capturing, turbulence, etc). Additionally, these simulations in Cartesian coordinates REQUIRE three dimensions to enforce proper spherically symmetric scaling ($\frac{1}{r^2}$ mass flux conservation, etc). This further restricts the CFL condition. The result is a massive amount of Riemann problems to be solved EVERY timestep, meaning large parallelization is essentially required for quality global heliosphere simulations.

The implementation of Dedner cleaning does not significantly effect computational time as it is updated at the end of a timestep as an operator source term, meaning it does NOT require expensive modifications to the Riemann solver or Godunov fluxes. This is accomplished by updating the MHD variables as normal and then using the newly uncleaned magnetic field values to update $\psi$ using forward Euler integration.

> While global heliosphere simulations are generally very expensive and require solving many Riemann problems every timestep, the operator split Dedner cleaning method implemented is inexpensive and simple compared to the finite volume update needed for the MHD variables.