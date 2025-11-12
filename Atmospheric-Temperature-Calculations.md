# The Sky Temperature

The sky temperature is a key component of the system temperature. The AtLAST sensitivity calculator calculates the sky temperature along the same lines as described in [ALMA memo 602](https://library.nrao.edu/public/memos/alma/main/memo602.pdf), albeit with a separate term for the temperature of the cosmic microwave background. The other difference is that in that ALMA uses the Atmospheric Transmission at Microwaves (_ATM_) model (Pardo, 2001), whereas we are using the _am_ model (Paine 2024). According to Tony, the key difference is that _am_ has the flexibility to give the output for any elevation whereas _ATM_ only provides the output at zenith. That said, when calculating the _am_ output, we have chosen to create the output at zenith so that we can use it in the same manner as described in the memo. In other words, the sky temperature is approximated as (NB: this is also function of the percentile water column, although this is left of for brevity)

$T_{sky}(\nu,z)=T_{atm}(1-e^{-\tau_0(\nu)*\sec(z)})$

The mean physical temperature, $T_{atm}$ is calculated using the parameters at zenith

$T_{atm}=\frac{T_{sky}(\nu,z=0)}{(1-e^{-\tau_0(\nu)})}$

Given the description as a physical temperature, this sounds like it should be independent of frequency. Indeed, in the [TIFUUN sensitivity calculator](https://github.com/tifuun/tifuun-sensitivity/tree/01ad2766e5032f9daec04757232fe0cd1886ab07), $Tp_{atm}$ is simply a constant. Yet using the above method, we do not find $T_{atm}$ to be independent of frequency. Where is the inconsistency? Is there some other difference between the _am_ and _ATM_ codes that's been missed? If $T_{atm}$ is constant, then why does the ALMA memo suggest this method of calculating it rather than just using a constant?

The first figure shows our current method with lines for $T_{sky}(\nu,z=0)$, $T_{atm}$ and $T_{sky}(\nu,z=45)$, assuming a H$_2$O profile of 25%. Clearly $T_{atm}$ here is not the physical temperature. The second figure shows how $T_{sky}(\nu,z=45)$ changes if a constant $T_{atm}=273K$. The change is minimal, at least for this zenith (it becomes important for high zenith angles, which we won't be able to observe at anyway).

<img width="500" height="400" alt="Temperatures" src="https://github.com/user-attachments/assets/b17e54a5-8bc8-4ee8-b0aa-33c8f5812b8f" />
  <img width="500" height="400" alt="Fixed Tatm" src="https://github.com/user-attachments/assets/e8d19fb9-ba2d-4912-b1cb-cb0e59094283" />






# References
am code downloaded from: https://zenodo.org/records/13748403 

am manual is here: https://zenodo.org/records/13748391
