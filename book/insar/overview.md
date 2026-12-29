(insar_overview)=
# InSAR


Synthetic Aperture Radar (SAR) satellites provide repeat-pass, complex-valued images of the Earth's surface. SAR interferometry (InSAR) exploits the phase difference between two or more such images. Using the information that this interferometric phase holds, we can observe displacements of the Earth's surface of a few millimetres. InSAR has become a widely used for monitoring natural hazards (such as volcanic activity, earthquakes and landslides) and displacement monitoring.

This part of book approaches InSAR from the tradition of mathematical geodesy at TU Delft, and therefore look at a time series of scatterers. The central idea is to treat InSAR as a **geodetic estimation problem**: every observation has a functional and a stochastic model, and every result comes with a quality description.

## Structure

**Foundations**

- [](insar_basics): from a SAR image to the double-difference phase.
- [](insar_viewing_geometry): what a line-of-sight observation tells us about 3-D motion, and what it does not.
- [](insar_delft_school): functional and stochastic model, best linear unbiased estimation, and testing.

**[Point scatterers (PS)](insar_ps)**: buildings, infrastructure and other strong, stable reflectors

- [](insar_ps_model)
- [](insar_ps_time)
- [](insar_ps_space)
- [](insar_ps_atmosphere)

**[Distributed scatterers (DS)](insar_ds)**: fields, meadows and other natural surfaces

- [](insar_ds_coherence)
- [](insar_ds_esm)
- [](insar_ds_lol)
- [](insar_ds_spams)

**Bringing it together**

- [](insar_aaa): how knowledge of the application helps to choose the right assumptions.

:::{admonition} Interactive figures
:class: tip
Many figures have sliders. Start the live code with the rocket button at the top of the page, wait until the kernel is ready, and try the questions below the figures. All simulations run in your browser, no installation needed. The observations in the simulations are synthetic, so you always know the true answer, a luxury that you will not have with real data.
:::
