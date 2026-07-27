The physical transitions of a star from the main sequence to the red giant branch are governed by the equations of stellar structure, nuclear physics, and thermodynamics. 
------------------------------
## 1. Stable hydrogen fusion in main sequence
During the main sequence phase, a star is in a state of stable thermodynamic and mechanical equilibrium. This is mathematically defined by two main concepts.
## Hydrostatic Equilibrium
The inward pull of gravity is perfectly balanced by the outward gradient of gas and radiation pressure: 
$$\frac{dP}{dr} = -\frac{G M(r) \rho(r)}{r^2}$$ 

* $P$: Total pressure ($P = P_{\text{gas}} + P_{\text{rad}}$)
* $G$: Gravitational constant
* $M(r)$: Mass enclosed within radius $r$
* $\rho(r)$: Density at radius $r$

## Chemical Formulation of Fusion
For stars like our Sun, energy is predominantly produced via the Proton-Proton (p-p) chain network. The net chemical/nuclear equation is: 
$$4 \, ^{1}\text{H} \rightarrow \, ^{4}\text{He} + 2e^{+} + 2\nu_e + 2\gamma$$ 
The conversion efficiency converts mass directly into energy via Einstein's mass-energy equivalence equation. The mass deficit $\Delta m$ is approximately $0.7\%$ of the initial hydrogen mass:
$$E = \Delta m \cdot c^2$$ 
## Nuclear Energy Generation Rate
The energy generated per unit mass per second ($\epsilon_{pp}$) depends strongly on the core temperature $T$: 
$$\epsilon_{pp} \propto \rho X^2 T^4$$ 

* $X$: Mass fraction of hydrogen ($\approx 0.70$ initially)

------------------------------
## 2. Depletion of hydrogen and contraction of the core
When core hydrogen is fully depleted ($X \rightarrow 0$), the core becomes an inert ball of helium ash ($Y \approx 1$). 
## Loss of Thermal Pressure and Gravitational Contraction
Because nuclear energy generation ($\epsilon$) drops to zero in the core, the temperature gradient cannot sustain the heat loss. The core loses pressure support, violating hydrostatic equilibrium ($dP/dr < \vert{}G M \rho / r^2\vert{}$). Gravity drives an isothermal contraction, governed by the Virial Theorem: 
$$2K + U = 0 \implies K = -\frac{1}{2}U$$ 

* $U$: Gravitational potential energy ($U \propto -G M^2 / R_{\text{core}}$)
* $K$: Thermal kinetic energy ($K = \frac{3}{2} N k_B T_{\text{core}}$)

As the core contracts, its radius $R_{\text{core}}$ decreases. This causes the gravitational potential energy $U$ to become more negative, which forces the internal thermal kinetic energy $K$ and the core temperature $T_{\text{core}}$ to increase: 
$$\Delta T_{\text{core}} \propto \frac{G M_{\text{core}}}{R_{\text{core}}}$$ 
## The Schönberg-Chandrasekhar Limit
A non-fusing isothermal core can only support a limited fraction of the star's total mass. This structural breakdown is defined by the Schönberg-Chandrasekhar limit: 
$$\left(\frac{M_{\text{core}}}{M_{\text{total}}}\right)_{\text{SC}} \approx 0.10 \left(\frac{\mu_{\text{envelope}}}{\mu_{\text{core}}}\right)^2$$ 

* $\mu$: Mean molecular weight of the plasma.
* For a fully ionized hydrogen envelope, $\mu_{\text{envelope}} \approx 0.6$.
   * For a fully ionized helium core, $\mu_{\text{core}} \approx 1.34$.

When the helium core mass exceeds roughly $8-10\%$ of the total stellar mass, it can no longer support the weight of the outer envelope. This forces the core to contract rapidly while heating up the boundary layer directly outside it. 
------------------------------
## 3. Eventual expansion to become giants and red giants
The rapid contraction of the helium core releases tremendous gravitational energy, heating a thin layer of unburned hydrogen directly above it to fusion temperatures. 
## Hydrogen Shell Fusion Chemical Equation
The shell reaches higher temperatures than the main-sequence core, triggering the highly temperature-sensitive CNO (Carbon-Nitrogen-Oxygen) cycle. The net chemical result is identical to the p-p chain ($4 \, ^{1}\text{H} \rightarrow \, ^{4}\text{He}$), but the reaction rate formula scales much more steeply with temperature: 
$$\epsilon_{\text{CNO}} \propto \rho X X_{\text{CNO}} T^{16} \text{ to } T^{20}$$ 

* $X_{\text{CNO}}$: Mass fraction of C, N, and O elements acting as catalysts. 

Because of the high power exponent ($T^{16}$), a slight increase in temperature from the contracting core causes the shell's energy production rate to skyrocket. 
## The Mirror Principle (Core Contraction vs. Envelope Expansion)
To understand why this causes the outer layers to expand rather than shrink, we look at the Stellar Virial Theorem applied to a dual-zone system (core and envelope). This behavior can be simplified by the energy conservation equation of a polytropic envelope: 
$$E_{\text{total}} = -\int_{0}^{M} \frac{G M(m)}{r} dm + \int_{0}^{M} u \, dm$$ 
When the core contracts drastically, the deep gravitational potential well binds the core tightly. To balance the total thermal and gravitational structural equilibrium across the star's radius boundary, the envelope must absorb the excess energy flux.
The structural equations force an inversion known as the mirror principle:
$$\frac{\Delta R_{\text{envelope}}}{R_{\text{envelope}}} \approx -C \cdot \frac{\Delta R_{\text{core}}}{R_{\text{core}}}$$ 

* $C$: A positive structural constant determined by the density contrast.

As $\Delta R_{\text{core}}$ shrinks (negative value), $\Delta R_{\text{envelope}}$ must swell outwards (positive value).
## Ideal Gas Law and Surface Cooling
As the outer layers expand to enormous radii, the density of the envelope ($\rho$) drops dramatically. According to the Ideal Gas Law: 
$$P = \frac{\rho k_B T}{\mu m_H}$$ 
The drop in density and structural pressure causes the gas to undergo adiabatic-like expansion, lowering the envelope's overall internal temperature. This temperature drop is expressed at the surface via the Stefan-Boltzmann Law:
$$L = 4\pi R^2 \sigma T_{\text{eff}}^4 \implies T_{\text{eff}} = \left(\frac{L}{4\pi R^2 \sigma}\right)^{1/4}$$ 

* $L$: Luminosity
* $R$: Radius
* $\sigma$: Stefan-Boltzmann constant
* $T_{\text{eff}}$: Effective surface temperature

Because the radius $R$ expands by a factor of 100 to 1000, the surface temperature $T_{\text{eff}}$ drops significantly down to $3,000\text{ K} - 4,000\text{ K}$, shifting the peak emission wavelength into the red spectrum. 

