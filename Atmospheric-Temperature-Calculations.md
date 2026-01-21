# The Sky Temperature

The sky temperature is a key component of the system temperature. The AtLAST sensitivity calculator calculates the sky temperature along the same lines as described in [ALMA memo 602](https://library.nrao.edu/public/memos/alma/main/memo602.pdf), albeit with a separate term for the temperature of the cosmic microwave background. The other difference is that in that ALMA uses the Atmospheric Transmission at Microwaves (_ATM_) model (Pardo, 2001), whereas we are using the _am_ model (Paine 2024). According to Tony, the key difference is that _am_ has the flexibility to give the output for any elevation whereas _ATM_ only provides the output at zenith. That said, when calculating the _am_ output, we have chosen to create the output at zenith so that we can use it in the same manner as described in the memo. In other words, the sky temperature is approximated as (NB: this is also function of the percentile water column, although this is left of for brevity)

$T_{sky}(\nu,z)=T_{atm}(1-e^{-\tau_0(\nu)*\sec(z)})$

The mean physical temperature, $T_{atm}$ is calculated using the parameters at zenith

$T_{atm}=\frac{T_{sky}(\nu,z=0)}{(1-e^{-\tau_0(\nu)})}$

Given the description as a physical temperature, this sounds like it should be independent of frequency. Indeed, in the [TIFUUN sensitivity calculator](https://github.com/tifuun/tifuun-sensitivity/tree/01ad2766e5032f9daec04757232fe0cd1886ab07), $Tp_{atm}$ is simply a constant. Yet using the above method, we do not find $T_{atm}$ to be independent of frequency. Where is the inconsistency? Is there some other difference between the _am_ and _ATM_ codes that's been missed? If $T_{atm}$ is constant, then why does the ALMA memo suggest this method of calculating it rather than just using a constant?

The first figure shows our current method with lines for $T_{sky}(\nu,z=0)$, $T_{atm}$ and $T_{sky}(\nu,z=45)$, assuming a H2O profile of 25%. Clearly $T_{atm}$ here is not the physical temperature. The second figure shows how $T_{sky}(\nu,z=45)$ changes if a constant $T_{atm}=273K$. The change is minimal, at least for this zenith (it becomes important for high zenith angles, which we won't be able to observe at anyway).

<img width="500" height="400" alt="Temperatures" src="https://github.com/user-attachments/assets/b17e54a5-8bc8-4ee8-b0aa-33c8f5812b8f" />
  <img width="500" height="400" alt="Fixed Tatm" src="https://github.com/user-attachments/assets/e8d19fb9-ba2d-4912-b1cb-cb0e59094283" />

Note that this is not just an issue with using the am code. The same issue is present if we use the output of atm in casa, as shown below.

<img width="591" height="456" alt="image" src="https://github.com/user-attachments/assets/8a1162d9-5070-4cfa-a26a-5b1b4555b38d" />

Scott Paine, the author of am, pointed out that the configuration files include $T_{CMB}$ by default, something that we include separately and so are double counting. This does reduce $T_{atm}$ at the short frequencies, but doesn't remove the problem entirely (see below).

<img width="591" height="456" alt="image" src="https://github.com/user-attachments/assets/929323dc-40b6-45a6-bbad-665bc3523eb9" />

He also pointed out that "Eq. 8 in that ALMA memo assumes an isothermal atmosphere, whereas the actual effective temperature is a weighted average that will depend on the vertical optical depth profile of the main absorbing species, typically water vapor but also ozone near the center of strong O3 lines.  For this reason, it’s most accurate to compute the spectral brightness temperature of the sky at different elevations directly from am" Yoko Okada also mentioned that for the CHAI sensitivity calculator, they create tables at different elevations and interpolate. 

Ideally we want to avoid such a change if the difference is minor. In order to test how large the difference is, I create a table at a zenith angle of 45° and compare this $T_{sky}$ first with that found by reading in the $T_{sky}$ at zenith and then using the equations from the ALMA memo to adjust this to 45°; and second if we consider $T_{atm}$ to be constant.

<img width="582" height="448" alt="image" src="https://github.com/user-attachments/assets/db9825fe-9985-4b66-80fb-3031ce149223" />

<img width="582" height="448" alt="image" src="https://github.com/user-attachments/assets/3e8d148b-7b4e-4d8a-be20-9d883f64d752" />

Interestingly, we actually get a closer result if we don't force $T_{atm}$ to be constant. In both cases we can see that the problem is greatest when close to telluric lines and overall the differences are small given that the weather is an assumption anyway.

# Jupyter notebooks
Jupyter notebooks for testing all this can be found here: https://github.com/astromark/atlast_atmosphere_tests


# References
am code downloaded from: https://zenodo.org/records/13748403 

am manual is here: https://zenodo.org/records/13748391
