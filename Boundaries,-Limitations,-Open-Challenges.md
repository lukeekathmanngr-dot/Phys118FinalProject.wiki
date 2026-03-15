## Stability Limits

In Godunov type finite volume schemes, the time step must be sufficiently small compared to the grid spacing. Since each cell interface solves its own, local, independent Riemann problem, Riemann solutions between neighboring faces must not interfere 

## Resolution Constraints

The heliosphere is a massive system spanning over hundreds to thousands of AU. Because of this, we are greatly limited in our resolution in order to keep computational time realistic. This limitation makes MHD essentially required for a simulation seeking to capture the extreme length and timescales of the heliosphere. However, adaptative and mesh refinement can help these resolution constraints by increasing the resolution in a region either set by the user (static) or in a region with a triggered refinement condition (adaptative, typically based on gradients). While these help resolve high resolution fluid phenomena, **we are unable to capture any kinetic effects because of the need to use a reduced ideal MHD model for computational efficiency**. Luckily, Dedner cleaning can be effect in MHD simulations without extremely fine resolution, meaning the resolution constraints affect the types of observable physics and not the utility of our cleaning mechanism

> Resolution constraints in global heliosphere models force us to lose kinetic information in exchange for computational efficiency. Luckily however, Dedner cleaning can still be used effectively in the MHD regime without extremely fine resolution.

## Scaling Challenges, Model Breakdown

As previously discussed, one of the biggest challenges with global heliosphere simulations is dealing with the massive time and length scales of the heliosphere: hundreds of years, hundreds of AU. This makes retaining kinetic information extremely difficult and computationally expensive, though some models use a hybrid scheme near shocks or other interesting phenomena.



## Computational Cost

Global heliosphere simulations tend to be very expensive, even when using a reduced ideal MHD model due to the system's extreme length and time scales. While the base simulation grid can be relatively coarse, very high resolution is desired near the inner radial boundary condition (ensure smooth spherical outflow in Cartesian coordinates) and near sharp gradients (high resolution shock capturing, turbulence, etc). Additionally, these simulations in Cartesian coordinates REQUIRE three dimensions to enforce proper spherically symmetric scaling ($\frac{1}{r^2} mass flux conservation, etc). This further restricts the CFL condition. The result is a massive amount of Riemann problems to be solved EVERY timestep, meaning large parallelization is essentially required for quality global heliosphere simulations.

The implementation of Dedner cleaning does not significantly effect computational time as it is updated at the end of a timestep as a source term, meaning it does NOT require expensive modifications to the Riemann solver or Godunov fluxes. This is accomplished by updating the MHD variables as normal and then using the newly uncleaned magnetic field values to update $\psi$ using forward Euler integration.

> While global heliosphere simulations are generally very expensive and require solving many Riemann problems every timestep, the Dedner cleaning method implemented is inexpensive and simple compared to the finite volume update needed for the MHD variables.