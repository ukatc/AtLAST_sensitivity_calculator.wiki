Note created by Akira Endo

***


<img width="580" alt="akirasdiagram" src="https://github.com/user-attachments/assets/40a57b23-8468-4201-a57b-4cb292ed31ce" />

## Introduction
* Here we calculate the sensitivity (noise equivalent flux density, NEFD) of single pixel and single channel of a single-mode KID-based spectrometer, such as an on-chip filterbank spectrometer.

  * The calculation is similar to what is presented in the DESHIMA first-light paper (Endo et al., Nature Astronomy 2019 --- paper downloadable from https://research.tudelft.nl/en/publications/first-light-demonstration-of-the-integrated-superconducting-spect)

  * The calculation is similar to the deshima-sensitivity code https://github.com/deshima-dev/deshima-sensitivity

* For multi-mode systems (absorbers) the calculation will be different!

## Calculating the loading power on the KID
The first step is to calculate the power absorbed by the KID.

We begin with calculating the power spectral density (W/Hz) as a function of frequency.

$$
\begin{equation}
\begin{split}
PSD_\mathrm{KID}(F)&= \eta_\mathrm{chip}(1-\eta_\mathrm{co})\cdot hF\cdot O(F, T_\mathrm{co})\\
&+ \eta_\mathrm{chip}\eta_\mathrm{co}(1-\eta_\mathrm{fwd})\cdot hF\cdot O(F, T_\mathrm{amb})\\
&+ \eta_\mathrm{chip}\eta_\mathrm{co}\eta_\mathrm{fwd}(1-\eta_\mathrm{atm})\cdot hF\cdot O(F, T_\mathrm{p,atm})\\
&+ \eta_\mathrm{chip}\eta_\mathrm{co}\eta_\mathrm{fwd}\eta_\mathrm{atm}\cdot hF\cdot O(F, T_\mathrm{CMB})
\end{split}
\end{equation}
$$

Here, $O(F, T)$ is the Bose-Einstein photon-occupation number

$$
O(F, T) = \frac{1}{\exp(hF/kT)-1}
$$

See the drawing for the definition of the terms.

Note

* The loading from the chip temperature is certainly negligible, so I have omitted it.

* We assume that the astronomical source is faint, and it does not contribute to the loading on the KID.

* In the Rayleigh-Jeans limit, $O(F, T)$ → kT/hF, so PSD → kT (this is what is assumed for the coherent receiver sensitivity calculation).

* Note that the CMB temperature (2.7K) would not be in the Rayleigh-Jeans limit

* Note that temperature of the cold optics (4K or 50K, depending on the design) will also not be in the Rayleigh-Jeans limit, so if this is significant, we cannot use PSD = kT to calculate it.

* The cold optics term might need to be further separated into multiple temperature stages (100mK, 4K, 50K, ..)

* For the atmosphere loading, is it in the Rayleigh-Jeans limit up to 950 GHz for AtLAST?

  * This could also affect the coherent receiver sensitivity calculation.

The power absorbed by the KID is

$$
P_\mathrm{KID}(F_\mathrm{0}) = \int^{F_\mathrm{max}}_{F\mathrm{min}} PSD_\mathrm{KID}(F)\: dF \sim PSD_\mathrm{KID}(F_\mathrm{0})\cdot \Delta F
$$

The approximation is for the narrow-band case, where $F_0$ is the center frequency (Hz), $\Delta F$ is the bandwidth (Hz), all efficiency terms $\eta$ can be regarded as constant within the channel band, and out-of-band contribution can be neglected.

Personal suggestion (discussion point)

* For a rigorous comparison between the instrument performance and the model, the approximation should not be used. But for the model of a generic sensitivity calculator, I think it is a good compromise between simplicity and accuracy.

## Calculating the photon-noise and Generation Recombination-noise limited NEP at the KID
If there is no excess noise (e.g., Two Level System noise), the NEP ($\mathrm{W\ Hz^{-0.5}}$) of the KID is

$$
NEP_\mathrm{ph} = \sqrt{2P_\mathrm{KID}hF + P_\mathrm{KID}^2/(\eta_\mathrm{pol}\Delta F)+4\Delta_\mathrm{g}P_\mathrm{KID}/\eta_{pb}}
$$

Note

* 1st term: Poisson noise

* 2nd term: Bunching (wave) noise (see https://tifuun.kibe.la/shared/entries/608f7331-cfd1-4ce6-8120-5f03bd42fa58 for an explanation of the presence of the $\eta_\mathrm{pol}$ term)

* 3rd term: quasiparticle recombination noise

* $\Delta_\mathrm{g}$ is the gap energy of the superconductor.

  * For aluminium, $\Delta_\mathrm{Al}=188 \:\mathrm{\mu eV}$

* Here I have used the narrow-band approximation.

  * For a more accurate treatment that integrates over the full band, you need to integrate noise, not power.

  * Ref: BSc Thesis Joris Tiebosch https://joristiebosch.github.io/thesis/

## Calculating the NEFD
The NEFD $\mathrm{W\ m^{-2} Hz^{-1}\ s^{0.5}}$ is calculated as

$$
NEFD_\mathrm{ph} = \frac{NEP_\mathrm{ph}}{\sqrt{2}\eta_\mathrm{pol}\eta_\mathrm{chip}\eta_\mathrm{co}\eta_\mathrm{fwd}\eta_\mathrm{atm}\eta_\mathrm{a}A_\mathrm{p}\Delta F}
$$

The $\sqrt{2}$ in the denominator is to account for NEP being defined for 0.5 s integration time. $\eta_\mathrm{pol}$ is 0.5 for a single-polarization pixel, and 1 for a dual-polarization pixel.

Note

* This does not include any losses due to overhead, such as off-source time spent during ON-OFF position switching.

## Notes from Mark Booth
Many of the parameters here can be related to the parameters we already use.
* $\eta_\mathrm{pol} = 0.5n_\mathrm{pol}$
* $\eta_\mathrm{fwd} = \eta_\mathrm{eff}$
* $\eta_\mathrm{atm} = t_\mathrm{r}$
* $T_\mathrm{p,atm} = T_\mathrm{atm}$

Single-mode means single polarisation. For dual polarisation, PKID should be multiplied by 2.