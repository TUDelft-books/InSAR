(insar_ds)=
# Distributed scatterers (DS)

Outside cities, point scatterers are rare. Meadows, arable land and natural terrain consist of distributed scatterers: resolution cells with many small reflectors, of which none dominates. If we want to know how the *soil itself* moves, and not the buildings on their foundations, these are the scatterers we need.

A single DS pixel is too noisy to use. The chapters explain step by step how to extract a reliable time series anyway:

1. [](insar_ds_coherence): measure the quality, and average over pixels that belong together.
2. [](insar_ds_esm): combine all interferograms into one optimal phase time series.
3. [](insar_ds_lol): what to do if the coherence is lost completely.
4. [](insar_ds_spams): a model for the motion of soft soils, and how to test it.
