We have shown the improved simulation results that occur with the implementation of Dedner cleaning and careful tuning of its parameters. The model is still incomplete and has many next steps to take as continuation for a research project.

* Continue to tweak the Dedner cleaning parameters. One idea is trying to set the hyperbolic cleaning speed to the max MHD wave speed across the simulation domain to ensure stability while transporting divergence errors as fast as possible.

After confirming robustness and stability with the Dedner cleaning parameters, additional physics can be added to the model:

* The model only takes solar wind and interstellar plasma. The model needs to self consistently include neutral hydrogen species coupled to the plasma through charge exchange. This is done through multifluid MHD simulations where the neutral fluids move as an unmagnetized, hydrodynamic fluid coupled to the plasma through charge exchange source terms. This actually allows some important kinetic information to be included in the simulation. This includes pickup ions and the highly non-Maxwellian neutral hydrogen distribution in the heliosphere and ISM. 

* Additional physics like magnetic reconnection, modeling pickup ions as a separate fluid, etc could be included in the model to increase agreeance with satellite data. Studies show that while global heliosphere models are great, they also miss a lot of physics because of the simplifications they must make to be computationally feasible. However, some of the physics can be added back inexpensively using non ideal MHD, resistivity, and similar modifications. 

* Lastly, to study the heliosphere over the solar cycle, time dependent boundary conditions at the inner radial boundary could be implemented. It would be very interesting to see how much the size, shape, etc of the heliosphere can change over an average solar cycle. 

