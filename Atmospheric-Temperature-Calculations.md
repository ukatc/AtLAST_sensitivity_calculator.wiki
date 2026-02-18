# The Sky Temperature

The sky temperature is a key component of the system temperature. The AtLAST sensitivity calculator calculates the sky temperature along the same lines as described in [ALMA memo 602](https://library.nrao.edu/public/memos/alma/main/memo602.pdf), albeit with a separate term for the temperature of the cosmic microwave background. The other difference is that in that ALMA uses the Atmospheric Transmission at Microwaves (_ATM_) model (Pardo, 2001), whereas we are using the _am_ model (Paine 2024). The key difference is that _am_ has the flexibility to give the output for any elevation whereas _ATM_ only provides the output at zenith. That said, when calculating the _am_ output, we have chosen to create the output at zenith so that we can use it in the same manner as described in the memo. In other words, the sky temperature is approximated as 

$T_{sky}(z)=T_{atm}(1-e^{-\tau_0*\sec(z)})$

The mean physical temperature, $T_{atm}$ is calculated using the parameters at zenith

$T_{atm}=\frac{T_{sky}(z=0)}{(1-e^{-\tau_0})}$

Given the description as a physical temperature, this sounds like it should be independent of frequency. Indeed, in the [TIFUUN sensitivity calculator](https://github.com/tifuun/tifuun-sensitivity/tree/01ad2766e5032f9daec04757232fe0cd1886ab07), $Tp_{atm}$ is simply a constant. Yet using the above method, we do not find $T_{atm}$ to be independent of frequency. 

The first figure shows our current method with lines for $T_{sky}(\nu,z=0)$, $T_{atm}$ and $T_{sky}(\nu,z=45)$, assuming a H2O profile of 25%. Clearly $T_{atm}$ here is not the physical temperature. The second figure shows how $T_{sky}(\nu,z=45)$ changes if a constant $T_{atm}=273K$. The change is minimal, at least for this zenith (it becomes important for high zenith angles, which we won't be able to observe at anyway).

<img width="500" height="400" alt="Temperatures" src="https://github.com/user-attachments/assets/b17e54a5-8bc8-4ee8-b0aa-33c8f5812b8f" />
  <img width="500" height="400" alt="Fixed Tatm" src="https://github.com/user-attachments/assets/e8d19fb9-ba2d-4912-b1cb-cb0e59094283" />

Note that this is not just an issue with using the am code. The same issue is present if we use the output of atm in casa, as shown below.

<img width="591" height="456" alt="image" src="https://github.com/user-attachments/assets/8a1162d9-5070-4cfa-a26a-5b1b4555b38d" />

Scott Paine, the author of am, pointed out that the configuration files include $T_{CMB}$ by default, something that we include separately and so are double counting. This does reduce $T_{atm}$ at the short frequencies, but doesn't remove the problem entirely (see below).

<img width="591" height="456" alt="image" src="https://github.com/user-attachments/assets/929323dc-40b6-45a6-bbad-665bc3523eb9" />

He also pointed out that "Eq. 8 in that ALMA memo assumes an isothermal atmosphere, whereas the actual effective temperature is a weighted average that will depend on the vertical optical depth profile of the main absorbing species, typically water vapor but also ozone near the center of strong O3 lines.  For this reason, it’s most accurate to compute the spectral brightness temperature of the sky at different elevations directly from am" Yoko Okada also mentioned that for the CHAI sensitivity calculator, they create tables at different elevations and interpolate. 

## Planck law correction

What we missed before is that equation 10 of the ALMA memo could help us solve this. It points out that a correction for the Planck Law is required to get the noise temperature

$T_n = T \left(\frac{h\nu/kT}{e^{h\nu/kT}-1}\right)$

It says that $T_{sky}(z)$ needs to be corrected for this, which means setting $T=T_{sky}(z)=T_{atm}*(1-t_r)$ where $t_r$ is the transmittance. This is inconsistent with what we're doing for the [MKID instruments](https://github.com/ukatc/AtLAST_sensitivity_calculator/wiki/Sensitivity-Calculation-for-a-Single%E2%80%90mode-KID-based-Instrument), which does include this correction but applies it to the physical temperature of the atmosphere, $T_{atm}$, prior to multiplying by $1-t_r$ (assuming here a constant $T_{atm}$ as opposed to one calculated from $T_{sky}(z=0)$ and $\tau_0$). Whilst it would be good to understand this discrepancy, it's worth noting that the $T_{atm}$ as used in the ALMA memo is essentially a placeholder to convert from $T_{sky}(z=0)$ to an arbitrary zenith angle i.e.:

$T_{sky}(z,\nu) =  \frac{T_{sky}(z=0,\nu)}{(1-e^{-\tau_0(\nu)})} (1-e^{-\tau_0(\nu) \sec z})$

It's also worth noting that we've been using $T_b$ from _am_ as our $T_{sky}$. This is the thermodynamic brightness temperature. _am_ also has the option of outputting the Rayleigh-Jeans brightness temperature, $T_{RJ}$. These two are equated by 

$T_{RJ} = T_b \left(\frac{h\nu/kT_b}{e^{h\nu/kT_b}-1}\right)$

therefore we should probably just be using this from the start.

One question then is whether we should also be applying this correction to the other noise terms in the heterodyne $T_{sys}$ equation as we do in the MKID case. Thereby resulting in a system temperature of

$T_\mathrm{sys}(\nu)= \frac{h\nu}{\eta_\mathrm{eff}t_rk}(O(\nu, T_\mathrm{rx})  + (1-\eta_\mathrm{eff})\cdot O(\nu, T_\mathrm{amb})  + \eta_\mathrm{eff}\cdot O(\nu, T_\mathrm{sky})) )$

where 

$O(\nu, T) = \frac{1}{\exp(h\nu/kT)-1}$

Equation 5.7 of the _am_ manual appears to indicate note

$T_\mathrm{sys}(\nu)=T_{RJ}(\nu)+T_\mathrm{rx}$

Although I don't see an explanation as to why not. It's also unclear why that doesn't include a term for the ambient temperature.

Finally, note in [Kerr et al. (1997)](https://www.nrao.edu/meetings/isstt/papers/1997/1997101111.pdf) and [Kerr (1999)](https://web.archive.org/web/20031101114848id_/http://alma.nrao.edu:80/memos/html-memos/alma236/memo236.pdf) there is some debate over whether a zero-point fluctuation (of $h\nu/2k$) should also be included in the Planck law correction.



# Jupyter notebooks
Jupyter notebooks for testing all this can be found here: https://github.com/astromark/atlast_atmosphere_tests


# References
am code downloaded from: https://zenodo.org/records/13748403 

am manual is here: https://zenodo.org/records/13748391

Interferometry and Synthesis in Radio Astronomy: https://ui.adsabs.harvard.edu/abs/2017isra.book.....T/abstract


