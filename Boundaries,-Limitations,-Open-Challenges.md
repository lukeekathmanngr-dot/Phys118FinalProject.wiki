## Stability Limits

In Godunov type finite volume schemes, the time step must be sufficiently small compared to the grid spacing. Since each cell interface solves its own, local, independent Riemann problem, Riemann solutions between neighboring faces must not interfere, 

## Resolution Constraints

The heliosphere is a massive system spanning over hundreds to thousands of AU. Because of this, we are greatly limited in our resolution in order to keep computational time realistic. This limitation makes MHD essentially required for a simulation seeking to capture the extreme length and timescales of the heliosphere. However, adaptative and mesh refinement can help these resolution constraints by increasing the resolution in a region either set by the user (static) or in a region with a triggered refinement condition (adaptative, typically based on gradients). While these help resolve high resolution fluid phenomena, **we are unable to capture any kinetic effects because of the need to use a reduced ideal MHD model for computational efficiency**.

> Resolution constraints in global heliosphere models force us to lose kinetic information in exchange for computational efficiency. 

## Scaling Challenges, Model Breakdown

As previously discussed, one of the biggest challenges with global heliosphere simulations is dealing with the massive time and length scales of the heliosphere: hundreds of years, hundreds of AU. 

## Computational Cost

