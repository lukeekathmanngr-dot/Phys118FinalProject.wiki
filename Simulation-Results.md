> Our problem seeks to set an inner spherical boundary with solar wind conditions, an outer boundary with interstellar medium plasma conditions, and observe the interaction of the two different plasma states. We desire to observe and test different values for Dedner cleaning parameters $C_h$ (hyperbolic cleaning speed) and $C_p$ (parabolic cleaning speed) to see their effects on maintaining a physically accurate solution for the magnetic field. We neglect neutral atom-plasma interaction through charge exchange and keep the ISM unmagnetized as simplifications to test the Dedner cleaning implementation

## Results

We tested 7 different combinations of $C_p$ and $C_h$ to see their effects on the magnetic field evolution. **Note that due to the long time needed for the heliosphere to reach a steady state, we only simulate the initial expansion of the solar wind into the interstellar medium**. The dynamics of the Dedner cleaning and its effects on the magnetic field can still be seen during this initial expansion phase. For each configuration, we show a 2D slice in the X-Y (ecliptic) plane for each of the values of $C_p$ and $C_h$ with the time of the output snapshot and the magnetic field magnitude as an easily trackable Dedner cleaning. Note that in the ecliptic plane, the Parker spiral magnetic field can be expected to have a $\frac{1}{r^2}$ radial dependence in the ecliptic plane.

The initialized grid, which sets the radial solar wind boundary at 20 AU, a three cell thick blending layer to smooth initial gradients, and the rest interstellar medium conditions, looks like the following for reference:

<img width="1000" alt="BInitial" src="https://github.com/user-attachments/assets/72097c16-c60e-4733-8c25-a0c23408a5d6" />

1. $C_p=0$, $C_h=0$, t=10 (no cleaning)
<img width="1000" alt="NoClean" src="https://github.com/user-attachments/assets/84fe3046-ade5-4eeb-b093-9bcbce45d2d9" />

2. $C_p=8$, $C_h=1$, t=50
<img width="1000" alt="Cp8Ch1" src="https://github.com/user-attachments/assets/ec9be290-b44e-47e5-9768-da42486f078d" />

3. $C_p=1$, $C_h=1$, t=100
<img width="1000" alt="Cp1Ch1" src="https://github.com/user-attachments/assets/4c9652ff-10c9-4ce6-b95a-6e0b215a541e" />

4. $C_p=2$, $C_h=8$, t=100
<img width="1000" alt="Cp2Ch8" src="https://github.com/user-attachments/assets/23952850-ca7d-4dcd-b103-cf8210f72207" />

5. $C_p=8$, $C_h=5$, t=100
<img width="1000" alt="Cp8Ch5" src="https://github.com/user-attachments/assets/7ea6c08f-2086-4935-96d1-0edcb4c29462" />

6. $C_p=10$, $C_h=7$, t=100
<img width="1000" alt="cp10ch7" src="https://github.com/user-attachments/assets/6c1fcee5-d960-4003-b62e-675711fb8708" />

7. $C_p=1000$, $C_h=5$, t=100
<img width="1000" alt="cp100ch5" src="https://github.com/user-attachments/assets/871b679b-f940-4916-8fa8-caf6f47f23d2" />

## Discussion
The results of the magnetic field data for different cleaning parameters tell a very interesting story. When no cleaning is applied, we can see the magnetic field becomes unphysical very quickly and exhibits strong numerical artifacts, specifically right outside of the blend zone where divergence is first freely introduced into the field solver. This indicates that Dedner cleaning is ABSOLUTELY NECESSARY for our magnetized heliosphere simulations!

With Dedner cleaning turned on, 5/6 of the configurations tested resulted in a much more physically accurate and stable magnetic field with little numerical artifacts. Interesting enough, the results from all 5 of these stable configurations have extremely similar magnetic field structure. This is most likely because while the hyperbolic and parabolic speeds and their associated timescales vary, they are still short compared to the large heliosphere/solar wind dynamical timescale.