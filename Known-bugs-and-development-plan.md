** Maybe for the future move this to an issue **

# Planned improvements

* Update the code to make it easier to maintain in the future
* Implement spectral binning
* Add the flux from the interferometric channel to the oi data
* Improve data flagging
* Add calibration of differential visibilities and coherent visibilities

# Known issues

- [ ] Chopping problem, affecting ~15% of raw MATISSE data
- [x] Low flux issue fixed in July 2019, was an issue with handling interpolation in photometric channels

# Observables knowhow

* Squared visibilities Status: should be mostly OK for bright targets. Still some issues with faint targets
* Closure phases Status: works perfectly. Shows small biases close to 1-2 degrees.
    - [ ] Bispectrum amplitude
    - [x] Bispectrum phase (closure phase
* Linear (coherent) visibilities and phases Status: works but not completely implemented and tested
    - [ ] Visibility amplitude
    - [x] Visibility phase
* Differential visibilities and phases Status: works but chromatic OPD not yet corrected
    - [ ] Visibility amplitude
    - [x] Visibility phase

