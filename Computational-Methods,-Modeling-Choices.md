## Plasma Model, Problem Setup

* Due to the large length and time scales required for global heliosphere simulations, often up to thousands of AU (1 AU = 1.5e11 km), we need to use **magnetohydrodynamics** as kinetic simulations would be much too computationally expensive for out problem! This system length scale and its associated time scale are much larger than relevant kinetic plasma parameters in the solar wind (Debye length, cyclotron radius/frequency, plasma skin depth, inertial length, etc).

* We will model the interaction of the solar wind plasma with the interstellar medium plasma. Note that due to complexity, interstellar neutrals and charge exchange will NOT be included in this model. However, this is justified as we are interested in the behavior/cleaning of the magnetic field, which neutral atoms are NOT affected by.

* Additionally, we will keep the interstellar medium unmagnetized and only magnetize the solar wind for simplicity

* Our problem seeks to set an inner spherical boundary with solar wind conditions, a flat outer boundary with interstellar medium plasma conditions, and observe the interaction of the two different plasma states. We desire to observe and test different values for Dedner cleaning parameters $C_h$ (hyperbolic cleaning speed) and $C_p$ (parabolic cleaning speed) to see their effects on maintaining a physically accurate solution for the magnetic field.

## Assumptions, Moment Closure

## Coordinate System

## Discretization

## Code Package, Riemann Solver, Reconstruction, etc.

## Normalization

## Boundary Conditions