# MARLEY-Stainless-Steel-React-files
Repository of MARLEY react files and papers for neutrino-SS interactions

* [Guide to preparing inputs](docs/preparing_inputs.md)
* [Isotopes references](docs/isotope_references.md)

## MARLEY modifications

The `marley_patch/` directory contains modified MARLEY source files
that adjust the threshold between discrete nuclear levels and continuum
de-excitation. This prevents transitions above the highest accessible
discrete level from being incorrectly assigned to that level.

To apply these modifications, replace the corresponding source and
header files in your MARLEY installation and rebuild MARLEY.

**Note:** These modifications have only been tested with MARLEY v1.0.
Their compatibility with and necessity for other versions of MARLEY
have not been evaluated.