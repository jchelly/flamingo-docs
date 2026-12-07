Plotting colours
================

The colours below are the colour scheme used for each hydrodynamical
simulation in the main FLAMINGO papers. You can use them if you would like
your plots to be consistent, but feel free to pick your own colours.

The keys of ``FLAMINGO_COLOURS`` are the simulation names used in
:doc:`hydro`. Each value is a tuple of a LaTeX legend label and a colour code.

.. code-block:: python

    import matplotlib.pyplot as plt

    FLAMINGO_COLOURS = {
        # Fiducial models
        "L1_m9": (r"L1$\_$m9", "#117733"),
        "L2p8_m9": (r"L2p8$\_$m9", "#332288"),
        "L1_m10": (r"L1$\_$m10", "#DDCC77"),
        "L1_m8": (r"L1$\_$m8", "#CC6677"),
        # Astrophysics variations
        "fgas+2σ": (r"fgas$+2\sigma$", "#ABD0E6"),
        "fgas-2σ": (r"fgas$-2\sigma$", "#6AAED6"),
        "fgas-4σ": (r"fgas$-4\sigma$", "#3787C0"),
        "fgas-8σ": (r"fgas$-8\sigma$", "#105BA4"),
        "M*-1σ": (r"M*$-\sigma$", "#FF8C40"),
        "M*-1σ_fgas-4σ": (r"M*$-\sigma+$fgas$-4\sigma$", "#CC4314"),
        "Jet": (r"JETS", "#71E543"),
        "Jet_fgas-4σ": (r"JETS fgas$-4\sigma$", "#55E18E"),
        # Cosmology variations
        "Planck": (r"Planck", "#44AA99"),
        "PlanckNu0p24Fix": (r"PlanckNu0p24Fix", "#999933"),
        "PlanckNu0p24Var": (r"PlanckNu0p24Var", "#AA4499"),
        "PlanckNu0p48Fix": (r"PlanckNu0p48Fix", "#7A4214"),
        "LS8": (r"LS8", "#882255"),
        "LS8_fgas-8σ": (r"LS8_fgas$-8\sigma$", "#7B68EE"),
        "PlanckDCDM12": (r"PlanckDCDM12", "#FFD700"),
        "PlanckDCDM24": (r"PlanckDCDM24", "#FFA500"),
        # No cooling
        "NoCooling": (r"no-cooling", "#000000"),
    }

    fig, ax = plt.subplots(figsize=(8, 6))
    for i, (name, (label, colour)) in enumerate(FLAMINGO_COLOURS.items()):
        y = -i
        ax.plot([0, 1], [y, y], color=colour, lw=6)
        ax.text(1.05, y, label, va="center")
        ax.text(2.1, y, colour, va="center", family="monospace")
    ax.set_xlim(0, 2.6)
    ax.axis("off")
    plt.savefig("flamingo_colours.png", dpi=150, bbox_inches="tight")
    plt.close()

.. image:: ../images/flamingo_colours.png
   :alt: Recommended plotting colour for each FLAMINGO hydrodynamical simulation
