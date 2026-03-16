## Plasma Model, Problem Setup

* Due to the large length and time scales required for global heliosphere simulations, often up to thousands of AU (1 AU = 1.5e11 km), we need to use **magnetohydrodynamics** as kinetic simulations would be much too computationally expensive for out problem! This is valid since the system length and time scale are much larger than relevant kinetic plasma parameters in the solar wind (Debye length, cyclotron radius/frequency, plasma skin depth, inertial length, etc).

* We will model the interaction of the solar wind plasma with the interstellar medium plasma. Note that due to complexity, interstellar neutrals and charge exchange will NOT be included in this model. However, this is justified as we are interested in the behavior/cleaning of the magnetic field, which neutral atoms are NOT affected by.

* Additionally, we will keep the interstellar medium unmagnetized and only magnetize the solar wind for simplicity.

> Our problem seeks to set an inner spherical boundary with solar wind conditions, an outer boundary with interstellar medium plasma conditions, and observe the interaction of the two different plasma states. We desire to observe and test different values for Dedner cleaning parameters $C_h$ (hyperbolic cleaning speed) and $C_p$ (parabolic cleaning speed) to see their effects on maintaining a physically accurate solution for the magnetic field. We neglect neutral atom-plasma interaction through charge exchange and keep the ISM unmagnetized as simplifications to test the Dedner cleaning implementation

## Assumptions, Moment Closure

* We assume the magnetic field is frozen to the solar wind plasma, a valid assumption throughout the heliosphere as the conductivity is typically very large. It is this very mechanism that creates the Parker Spiral magnetic field - the solar wind "drags" out magnetic field lines from the sun as it escapes the corona. This allows us to assume infinite conductivity and use the ideal Ohm's law and the ideal induction equation for simplicity!

* Note that the solar wind is mostly a *collisionless plasma*, which often times required special treatment in MHD through pressure anisotropies and the generalized Ohm's law to account for kinetic effects. We have already seen that the frozen-in flux/infinite conductivity is a fair assumption and works well in the solar wind due to its large conductivity. This effectively restricts particle motion perpendicular to field lines through Larmor gyration, resulting in collective, fluid-like behavior along field lines on these perpendicular scales. However, individual particle motion parallel to field lines are not necessarily restricted and can behave differently than on the perpendicular scales. However, instead of trying to account for this through anisotropic pressure parallel and perpendicular to field lines, we instead assume the pressure is purely isotropic. **While this is not generally true in the solar wind, it is computationally simple and efficient for modeling. This is further justified by the fact that in the heliosheath and near the heliopause/termination shock, the plasma beta is typically much less that one, meaning effects from pressure and pressure anisotropies are minimal. Additionally, previous models that assume isotropic pressure have been successful at reproducing Voyager data. Thus, while it it not technically the most accurate representation of the solar wind pressure, it serves as a good, fast approximation for the large length and timescales of interest in global heliosphere simulations that works well in low beta regions of interest. **

* A significant problem in plasma fluid theory involves fluid moment closure: each higher order fluid equation (moment of the Vlasov equation) requires information about higher order moments. As is commonly done, we truncate at the second order moment (energy) by assuming the system is adiabatic (no heat transfer/flux), and adopt an ideal gas equation of state: $P=nkT$ where P is pressure, n is number density, k the Boltzmann constant, and T the temperature. 

> We truncate at the second order fluid moment (the energy equation) by assuming an adiabatic plasma (neglect heat flux, etc) along with an ideal gas equation of state, $P=nkT$, for moment closure.

## Coordinate System

* Due to spherical symmetry in the problem, specifically with spherical mass flux conservation, spherical coordinates seems like the natural option. However, in 3D simulations, spherical coordinate systems have a "singularity" axis near $\theta=0,\pi$ where volume and cells are not well defined ($dV=r^2 sin\theta d\theta d\phi dr$ approaches 0). Thus, we choose to use a cartesian coordinate system to avoid any complications with the singularity axis. Cartesian meshes are also easier to setup and more uniform. The X-Y coordinates define the ecliptic plane, and Z the vertical axis.

> We use a cartesian coordinate system over a spherical coordinate system due to its ease of implementation and to avoid the spherical singularity axis.

## Discretization

* In our problem, since we know the solar wind is accelerated to supersonic speeds, we know two discontinuities will form due to its interaction with the ISM: termination shock (solar wind transitions from super to subsonic, shock) and heliopause (pressure balance between solar wind and ISM, tangential discontinuity). Additionally, a bow shock has the possibility to form on the ISM depending on its initial speed (ISM transitions from super to subsonic, shock). Thus, we need a scheme and discretization with good shock capturing abilities. A **finite volume Godunov type scheme** is a perfect fit as they utilize Riemann solvers to solve a Riemann problem at each cell interface to update the solution. This fundamentally allow discontinuities to form by tracking possible waves/characteristics in the MHD system. Additionally, we gain the advantage of finite-volume schemes preserving exact conservation and ease of implementation of advanced mesh techniques like adaptive mesh refinement.

> We use a Godunov type finite-volume solver for strong shock capturing, exact conservation, and ease of use of mesh refinement techniques.

## Code Package, Dedner Cleaning Implementation, Riemann Solver, etc.

* We choose to use Athena++, a modern, Godunov type, finite volume astrophysical magnetohydrodynamic code with robust coordinate systems, mesh refinement, customization, etc. Note that Athena++ uses constrained transport to keep the magnetic field divergence free and does NOT have a built in implementation for divergence cleaning. Thus, we must implement a new scalar variable $\psi$ to the code and update it after every magnetic update using the previously described evolution equation. This can be simply done with little code modification by treating the update of $\psi$ as an operator split source term as it does NOT need to be updated using Godunov fluxes/Riemann solvers. This means we proceed with a finite volume update for the MHD variables as normal and then use the new, updated, non-cleaned magnetic field values to update psi. The new values of psi are then used in the CT update to consequently clean the magnetic field.

We configure Athena++ with the following settings:

* Adiabatic ideal gas equation of state 

* HLLD Riemann solver

* Second order PLM reconstruction at cell interfaces

* Second order Van Leer predictor corrector time integrator

The HLLD Riemann solver is often the most balanced and robust for MHD simulations, with acceptable dissipation near discontinuities. The reconstruction and time integrator methods used are standard in the Athena++ framework. While higher order reconstruction and time integration methods could be beneficial, we stick with the Athena++ defaults for their balance of speed and robustness.

## Normalization

* All simulated quantities, including density, velocity, pressure, and magnetic fields are normalized to allow the simulation to run without a mix of very large and small quantities. For example, distances would be extremely large in SI units (thousands of AU) while pressure in SI units would be extremely small. By substituting dimensionless forms of variables multiplied by a scale factor (ex. $v = \hat{v}v_0$, with $v_0$ being a scale factor) into the MHD equations and accounting for these factors in gradients and time derivatives, one can derive a rescaled dimensionless form of the MHD equations

> The first normalization choices made are $x_0=1AU=1.496e^{11}$ m, $v_0=\frac{x_0}{t_0}=52.483$ m/s, and $\rho_0=8.3681e^{-27}=5m_p$ kg/cm^3. The velocity normalization is from an estimation of the sound speed of the solar wind at 1AU, and the mass density normalization from the mass density of the solar wind at 1AU. The pressure and magnetic field normalizations are $P_0 = 2.3e^{-11}$ N/m^2 and $b_0 = 5.38e^{-9}$ T. These are derived from conditions the normalized pressure and magnetic field must satisfy to ensure the dimensionless form of the equations work, specifically $P_0 = \rho_0v_0^2$ and $b_0 = \sqrt{\mu_0P_0}$. 

## Boundary Conditions, Input File, Initial Conditions

Our problem has a unique boundary condition issue: how do we set a spherical boundary condition on a cartesian grid? While Athena++ does not have a way to naturally achieve this using normal cartesian boundary conditions, it can be done by overwriting cell values every timestep. We define an inner radius, $r_{inner}=20$ AU, and set a thin, one cell thick radial layer just outside of this inner radius to solar wind values. Overwriting these values every timestep acts as an inflow/injection of solar wind at the inner radial boundary, effectively supplying a constant source of solar wind. We assume the solar wind at the inner boundary is spherically symmetric in density, velocity/momentum, and pressure. This agrees well with satellite observations, specifically with spherical mass flux conservation, and makes the computations and boundary handling much easier. The primitive fluid variables at the boundary are set to typical 1 AU values (from satellite data) and extrapolated to 20AU using spherical symmetry/conservation. The solar wind magnetic field at the boundary is set to the Parker Spiral magnetic field as derived by Eugene Parker in his famous 1958 paper. **Since the magnetic field is only initially set at the inner boundary, a great test of the code and Dedner cleaning is to see how well it can maintain and propagate a Parker spiral field as the solver expands the solar wind outward from the inner boundary!**

The interstellar medium is injected into the simulation domain using a boundary condition on $x_{outer}$. The values set here are standard and taken from remote and satellite observations. The remaining boundary conditions on x, y, and z are set to outflow. This effectively simulates our problem as physically accurate as possible in the simulation domain by constantly injecting solar wind and interstellar medium while allowing plasma out of the simulation domain to freely expand away.

The exact initial conditions are set as follows: interior to the inner radial boundary, all variables are set to floor values and zero velocity. This allows the region of space interior to 20AU to be "inactive" in the simulation, which is exactly what we want. When we overwrite the values on the radial boundary condition every timestep, we also overwrite the inner region to floor values to ensure it remains inactive throughout the simulation. We set the inner radial boundary as previously mentioned, and then use a three cell thick blending layer between the solar wind and ISM conditions to ease sharp initial gradients. The rest of the simulation domain is initially set to ISM values. This allows the solar wind to push and expand into the ISM, effectively capturing shocks and discontinuities smoothly. We found that this initial configuration works the best, specifically with limiting initial transient behavior. 

Because we use a Cartesian grid, we MUST simulate in three dimensions to ensure correct physical scaling. For example, in 2D cartesian, radial mass flux conservation means $\rho(r) = \rho_0 \frac{1}{r}$ while in 3D $\rho(r) = \rho_0 \frac{1}{r^2}$. Thus, 2D cartesian coordinates are NOT able to capture the correct radial symmetries and scaling needed for our problem. While this generally makes the simulation much more expensive, we can make our simulation "2.5D" by setting a normal 2D grid in x/y and then setting z to have only two cells (instead of one as seen in typical 2D simulations). This enforces the correct physics in the XY plane while keeping the simulation computationally inexpensive. To further ensure proper spherical symmetry with our solar wind injection, we apply static mesh refinement near the radial boundary. The base layer mesh is 64x64x2 cells.

> Our goal is to use the same problem setup/initial conditions as discussed for different combinations of $C_p$ and $C_h$ to see how the results change depending on the cleaning parameters used. 

