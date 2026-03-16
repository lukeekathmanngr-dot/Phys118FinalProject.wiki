## The Heliosphere - An Overview

> The heliosphere is typically defined as the region of magnetized plasma carved out of the interstellar medium by the solar wind, creating a "shield" from the harsh, high energy interstellar environment. The heliosphere consists of distinct regions separated by distinct boundaries: inner heliosphere -> termination shock (shock where the solar wind becomes subsonic) -> heliosheath/heliotail (the "nose" and "tail" of the heliosphere located after the termination shock) -> heliopause (tangential discontinuity separating the solar wind and interstellar medium).   
<div style="text-align: center;">
  <img width="1280" alt="image" src="https://upload.wikimedia.org/wikipedia/commons/4/43/PIA22835-VoyagerProgram%26Heliosphere-Chart-20181210.png" />
  <p style="margin-top: -1px;"><sub>https://upload.wikimedia.org/wikipedia/commons/4/43/PIA22835-VoyagerProgram%26Heliosphere-Chart-20181210.png</sub></p>
</div>

***

In the heart of our solar system, the Sun constantly ejects large amounts of magnetized plasma from its surface into space. Plasma is carried from the solar surface into the solar Corona (atmosphere) largely through extreme magnetic activity. Particles are heated so efficiently in the corona that they obtain enough thermal energy to escape solar gravity, forming the **solar wind**. In fact, the Solar photosphere, the Sun's "visible" surface layer, is typically near ~5800K, while the solar Corona is typically in excess of 1 million K. The mechanisms for generating this large thermal gradient are complex and debated, forming another entirely different research field in heliophysics. However, the specifics of these mechanisms do not matter in the context of global heliosphere simulations where the inner radial boundary is typically > 1 AU, far after the solar wind has been accelerated and heated in the corona.

As the magnetized solar wind streams mostly radially away from the sun, it remains relatively unimpeded until ~20-30 AU where it begins to interact with the surrounding **local interstellar medium (LISM)**. The LISM, specifically the **local interstellar cloud (LIC)**, is a warm (~6800K), low density, partially ionized gas composed of mostly (~90%) hydrogen surrounding our solar system. In the interstellar medium, an ionization source is needed for plasma to form from neutral atoms. These sources can include collisional/thermal ionization, photoionization, and radiation ionization. The interstellar medium is much too cold for collisional ionization to be significant, but photoionization and radiation ionization from nearby stars, supernova remnants, and other high energy astrophysical processes generally ionize a fraction of the neutral gas. The very local interstellar medium currently comprises ~25% ionized plasma and ~75% neutral gas. However, over very large timescales, the solar system travels great distances around the galactic center. This means the conditions of the very local interstellar medium also change with time as the solar system encounters different interstellar clouds. This can greatly change the density, temperature, ionization percentage, etc of the partially ionized gas surrounding our solar system. However, interstellar medium boundary conditions are taken to be constant during the comparatively much shorter simulation timelength. Some cool, recent studies have actually looked into what the heliosphere looked like in past interstellar conditions, an emerging field called paleo-heliophysics!

## Global Heliosphere Simulations - An Overview

> Global heliosphere simulations seek to resolve the large scale interaction of the magnetized solar wind and the surrounding partially ionized interstellar medium. 

The main coupling mechanism between plasma and the neutral interstellar gas is **charge exchange**, where inflowing interstellar neutrals collide with solar wind protons, effectively allowing the proton to "steal" the neutral atom's electron. This turns the solar wind ion into an **energetic neutral atom (ENA)** while the previously neutral interstellar atom becomes positively charged and "picked up" by the solar wind magnetic field, creating a new population of nonthermal ions known as **pickup ions** which heat and slow the solar wind. 

Interstellar neutral atoms constantly stream into the heliosphere from the ISM, penetrating the heliopause as these particles feel no electric/magnetic forces. These neutrals can undergo charge exchange with solar wind protons in two distinct thermodynamic regions: the pre-shocked solar wind interior to the termination shock or the heliosheath/heliotail after the termination shock and its associated heating. This creates three thermodynamically distinct populations of heliospheric neutral atoms that reflect the conditions they originated from: the interstellar neutrals, ENA's interior to the termination shock, and ENA's in the heliosheath/heliotail. Since the solar wind and the LISM are essentially collisionless, all of these distinct particle populations do not equilibrate thermally, creating a challenging, non-equilibrium, large scale plasma problem!


***


Common questions global heliosphere simulations seek to answer include:

1. What is the large scale structure/shape of the heliosphere? What instabilities can form that affect the long term structure of the heliosphere?

2. Where do boundary regions of the heliosphere, including the termination shock and heliopause, occur?

3. What is the best way to couple plasma and neutral gas dynamics?

among many more. Understanding the large scale structure of the heliosphere and its interaction with the interstellar medium is important for multiple reasons. First, it allows us to better understand and predict the environment of the far reaches of our solar system, crucial for future space missions intended on traversing near or out of heliospheric boundaries. Second, it allows us to understand more about other stars and their associated astrospheres. Lastly, it enables us to study our "place in space" and how the heliosphere responds to different interstellar conditions, useful for studying both the past and future conditions of our solar system!

## Magnetohydrodynamics (MHD) - A (Very Quick) Overview

> MHD is a reduced plasma model derived from kinetic theory that is typically valid for low frequency, long wavelength phenomena where the system size is much greater than relevant characteristic plasma length scales ($L >> \lambda_D, r_{Li}$ (ion Larmor radius), $r_{Le}$ (electron Larmor radius), $d_{0}$ (plasma skin depth), etc) and time scales ($T >> \omega_{ci}, \omega_{ce}, \omega_{pe}, \omega_{pi}$, etc). It treats the plasma as a single, conducting fluid which interacts self-consistently with magnetic fields, combining the Euler equations of fluid flow with Maxwell's equations of electromagnetism.

The ideal MHD equations, which assume a perfectly conducting fluid and neglects higher order kinetic effects (viscosity, heat conduction, etc), can be expressed in conservative form as a hyperbolic set of partial differential equations

<div style="text-align: center;">
  <img width="325" alt="image" src="https://github.com/user-attachments/assets/b299dd72-1008-4d03-bb89-f5c3242050b5" />
  <p style="margin-top: -1px;"><sub>https://princetonuniversity.github.io/Athena-Cversion/AthenaEqns.html</sub></p>
</div>

representing mass, momentum, and energy conservation, along with the ideal induction equation for the evolution of the magnetic field, P* representing the total pressure, and E representing the total energy density. **Note an additional constraint with the magnetic field must be satisfied, $\nabla \cdot B=0$, to ensure physically admissible magnetic field configurations**. 


***

MHD is typically derived assuming certain ordering limits, and often assumes the plasma is collisional: the collisional timescale is much less than the system timescale. This ensures the plasma thermally equilibrates, acting as a collective, isotropic conducting fluid described by density, velocity, pressure, and magnetic field rather than a large collection of particles. While the solar wind is mostly collisionless, especially past 20 AU, MHD can still be used to model kinetic effects by allowing for anisotropic pressure distributions (parallel vs. perpendicular to the magnetic field lines) and adopting a generalized Ohm's law which relates the plasma current density to the electric field, resistivity, electron inertia, etc, breaking the perfectly conducting assumption. 

## Dedner Cleaning For MHD Simulations

When carrying out computer simulations of the MHD equations, the fundamental equations must be discretized, turning them into recursive algebraic equations which can be solved. Many problems can arise due to this discretization, with one of the most important being the zero divergence of B condition. When approximated on a grid, magnetic fields can experience roundoff and discretization errors, which can lead to the zero divergence constraint being easily broken without careful consideration. Many methods have been theorized to control the magnetic divergence during a simulation, with constrained transport (CT) and Dednder cleaning being among the most popular. 

Constrained transport stores the magnetic field on cell edges as opposed to the cell centered hydrodynamic variables, using Faraday's law and Stokes' theorem to evolve the magnetic field. It does so by computing edge centered electric fields (using generalized Ohm's law to find E) and computing $\frac{\partial B}{\partial t} = - \nabla x E$ directly. Constrained transport is commonly used because it ensures if the magnetic field is initially divergence free, it will remain divergence free throughout the entire simulation! Thus, CT acts to prevent divergence errors from ever occurring during a timestep, assuming the field is initialized correctly. However, to ensure a divergence free field initially, a vector potential must be defined, and its curl must be taken to assign the magnetic field values (divergence of curl is always zero). For complicated field configurations not expressible using a vector potential or when using satellite data as input, the divergence is generally not zero, and large divergence errors can begin to accumulate in the simulation!

Dedner cleaning instead acts to damp/transport divergence errors away from the domain *AFTER* they have occured in a timestep. This is accomplished through the GLM-MHD (generalized Lagrange multiplier) formulation which adds an additional scalar field, $\psi$, coupled to the induction equation and zero divergence condition

<div style="text-align: center;">
  <img width="330" alt="image" src="https://github.com/user-attachments/assets/836df1a9-58e8-4315-ad42-0c4b103246a2" />
  <p style="margin-top: -1px;"><sub>https://www.sciencedirect.com/science/article/pii/S002199910196961X</sub></p>
</div>

where D is a linear differential operator. This scalar field is essentially used to "indirectly" control the magnetic divergence. The evolution equation for $\psi$ can be quite general (it turns out the evolution equation for the divergence of B and $\psi$ end up being the same form for ANY D). When D=0, then $\psi$ is just a Lagrange multiplier. Dedner et al. were the first to suggest D as a sum of hyperbolic and parabolic terms, allowing errors in the divergence of B to be transported and damped. The full derivation of this modified MHD system of equations can be found here: https://www.sciencedirect.com/science/article/pii/S002199910196961X. The new constrained GLM-MHD system of equations after adding the new scalar field $\psi$ do not affect the original mass, momentum, or energy equations, but modify the induction equation (shown previously) and add an evolution equation for $\psi$ after choosing D to be a sum of hyperbolic and parabolic terms:  

<div style="text-align: center;">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/0d1bd13d-f819-46d2-98d9-8f38d96fb1f1" />
   <p style="margin-top: -1px;"><sub>https://www.sciencedirect.com/science/article/pii/S002199910196961X</sub></p>
</div>

This constrained form of the MHD equations allow for more physically accurate solutions when simulating the MHD simulations by damping (parabolic correction) and transporting (parabolic wave correction) divergence errors from the simulation domain.

## Dedner cleaning: Importance for Global Heliosphere Simulations

One of the most fundamental goals of global heliosphere simulations is to track the interstellar magnetic field, starting at the sun, through the heliosphere and observe its interaction with the local interstellar magnetic field. Thus, it is extremely important magnetic fields are evolved in a physically consistent manner. 

> Dedner divergence cleaning and the constrained GLM-MHD formulation can help increase physical accuracy in global heliosphere simulations by ensuring the magnetic field remains divergence free and physically accurate. Divergence cleaning is crucial since the Parker Spiral magnetic field (used at the inner radial simulation boundary) is NOT easily defined by a vector potential, meaning the magnetic divergence is not initially zero! Additionally, when inputting time dependent boundary conditions, especially complex data from satellites, it is essentially guaranteed the magnetic field will not be divergence free, thus we need cleaning methods to keep our simulations stable and accurate! 

