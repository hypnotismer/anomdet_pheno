# signal_h125_upsilon_zll

Signal genpack for analysis samples with inclusive Higgs production:

- MG5: `p p > h` with `mH = 125 GeV`
- Pythia8: force `h -> Upsilon(1S) z`
- Pythia8: force `z -> e+ e-` or `mu+ mu-`
- Pythia8: force `Upsilon(1S) -> g g g`, matching the hadronic Upsilon training setup

Run example:

```bash
./run.sh 1000 ihepel9
```

The output HepMC file is written as `events.hepmc`.

This setup intentionally does not use the previous Python LHE-decay helper. The non-SM `h -> Upsilon(1S) z` decay is injected through the Pythia8 particle data card, because the current MG5 `sm-no_b_mass` model does not contain an `h-Upsilon-z` vertex for MadSpin.
