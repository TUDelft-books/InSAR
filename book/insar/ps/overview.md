(insar_ps)=
# Point scatterers (PS)

A point scatterer is a resolution cell that is dominated by one strong reflector, for example the corner between a façade and the pavement. Its phase is stable for years, so we can use it at the full resolution of the image and follow it through time. The technique is called point (or persistent) scatterer interferometry, **PSI**.

The estimation problem has three nuisances that have to be solved: the ambiguities, the atmosphere, and the noise of the scatterer itself. The chapters follow the order in which the Delft approach deals with them:

1. [](insar_ps_model): which parameters are in the phase, and how precise is each scatterer?
2. [](insar_ps_time): find the integer cycles for each arc separately.
3. [](insar_ps_space): connect the arcs, and use the network to detect and repair errors.
4. [](insar_ps_atmosphere): separate atmospheric delay from displacement.

In practice steps 2 to 4 are repeated: once the atmosphere is removed, the ambiguities are easier to resolve and more scatterers can be added.
