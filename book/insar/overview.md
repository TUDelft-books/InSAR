(insar_overview)=
# InSAR

With radar interferometry (InSAR) we can observe displacements of the Earth's surface of a few millimetres, from a satellite at 700 km altitude. But the satellite does not measure displacement. It measures a *phase*, which is ambiguous, relative, and disturbed by the atmosphere. Going from this phase to a reliable statement such as "this dike subsides by 4 mm per year" requires a model, assumptions and quality control.

This part explains how that is done in the group for Mathematical Geodesy and Radar Remote Sensing at TU Delft. The central idea is to treat InSAR as a **geodetic estimation problem**: every observation has a functional and a stochastic model, and every result comes with a quality description.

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
