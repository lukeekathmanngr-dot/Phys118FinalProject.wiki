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

The main coupling mechanism between plasma and the neutral gas is **charge exchange**, where an inflowing interstellar neutral collides with a solar wind proton, effectively allowing the proton to "steal" the neutral atom's electron. This turns the solar wind ion into an **energetic neutral atom (ENA)** while the previously neutral interstellar atom becomes positively charged and "picked up" by the solar wind magnetic field, creating a new population of ions known as **pickup ions** which heat the solar wind. 

Interstellar neutral atoms constantly stream into the heliosphere from the ISM, penetrating the heliopause as these particles feel no electric/magnetic forces. These neutrals can undergo charge exchange with solar wind protons in two distinct thermodynamic regions: the pre-shocked solar wind interior to the termination shock or the heliosheath/heliotail after the termination shock and its associated heating. This creates three thermodynamically distinct populations of heliospheric neutral atoms that reflect the conditions they originated from: the interstellar neutrals, ENA's interior to the termination shock, and ENA's in the heliosheath/heliotail. Since the solar wind is essentially collisionless, all of these distinct particle populations do not equilibrate thermally, creating a challenging, non-equilibrium, large scale plasma problem!


***


Common questions global heliosphere simulations seek to answer include:

1. What is the large scale structure/shape of the heliosphere? What instabilities can form that affect the long term structure of the heliosphere?

2. Where do boundary regions of the heliosphere, including the termination shock and heliopause, occur?

3. What is the best way to couple plasma and neutral gas dynamics?

among many more. Understanding the large scale structure of the heliosphere and its interaction with the interstellar medium is important for multiple reasons. First, it allows us to better understand and predict the environment of the far reaches of our solar system, crucial for future space missions intended on traversing near or out of the boundaries heliosphere. Second, it allows us to understand more about other stars and their associated astrospheres. Lastly, it enables us to study our "place in space" and how the heliosphere responds to different interstellar conditions, useful for studying both the past and future conditions of our solar system!

## Magnetic Divergence Cleaning In Magnetohydrodynamic (MHD) Simulations