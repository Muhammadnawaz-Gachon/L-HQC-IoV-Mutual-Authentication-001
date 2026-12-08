# L-HQC: Formal Verification and Network Simulation

Reproducibility material for **L-HQC**, a four-party HQC-based mutual authentication and trust-establishment protocol for vehicular networks (V1 = vehicle, R1 = RSU, TR = trust root, V2 = second vehicle; messages M1–M8).

## Contents

```
L-HQC/
├── README.md
├── formal/
│   ├── L-HQC.hlpsl          # AVISPA model
│   └── L-HQC.spdl           # Scyther model
├── simulation/
│   ├── omnetpp.ini          # all simulation configurations and parameters
│   ├── LHQCScenario.ned     # simulation network (RSUs, trust root)
│   ├── LHQCMessage.msg      # L-HQC messages M1–M8
│   ├── LHQCCarApp.cc / .h / .ned        # vehicle: V1, V2 and attacker roles
│   ├── LHQCRsuApp.cc / .h / .ned        # RSU (R1)
│   ├── LHQCTrustRootApp.cc / .h / .ned  # trust root (TR)
│   └── lhqc_analysis.py     # computes the result tables from OMNeT++ output
└── results/
    └── lhqc_summary.csv     # results of all runs
```

## Formal verification

| File | Tool |
|---|---|
| `formal/L-HQC.hlpsl` | AVISPA (OFMC and CL-AtSe back-ends) |
| `formal/L-HQC.spdl` | Scyther |

```
avispa formal/L-HQC.hlpsl --ofmc
avispa formal/L-HQC.hlpsl --cl-atse
scyther-linux formal/L-HQC.spdl
```

## Network simulation

**Tools:** OMNeT++ 6.4.0, Veins 5.3.1, SUMO 1.22.0 (Erlangen road network from the Veins example).

The `simulation/` folder contains the L-HQC application code added to Veins 5.3.1, the scenario and the configuration file.

1. In a Veins 5.3.1 project, place the `.cc`, `.h`, `.ned` and `.msg` files in `src/lhqc/`, and `omnetpp.ini` and `LHQCScenario.ned` in `examples/lhqc/` (together with the Veins Erlangen files `erlangen.net.xml`, `erlangen.poly.xml`, `config.xml` and `antenna.xml`).
2. Add `src/lhqc` and `examples/lhqc` to the NED source folders, then build the project.
3. Start the SUMO launcher: `python bin/veins_launchd -vv -p 9999 -c <SUMO>/bin/sumo`
4. Run a configuration, for example:
   ```
   opp_run -u Cmdenv -c Erlangen100 -l ../../src/veins -n ../../src/veins:../../src/lhqc:.:../veins omnetpp.ini
   ```
5. Summarise the results: `python lhqc_analysis.py "results/*.sca"`

### Main configurations (`omnetpp.ini`)

| Config | Scenario |
|---|---|
| `Erlangen25`, `Erlangen50`, `Erlangen75`, `Erlangen100` | Erlangen, (N_V, N_R) = (25,1) (50,1) (50,2) (75,1) (100,1) (100,2) (100,4), 300 s |
| `ErlangenAttack` | Erlangen, 100 vehicles, 2 RSUs, forged-M5 attacker, pre-fix vs. post-fix |
| `Scale50`, `Scale100` | 3 km highway, 50 / 100 vehicles, 1–4 RSUs, 120 s |
| `Honest`, `PreFix`, `PostFix` | 3 vehicles, 1 RSU (basic demonstration) |

All runs use seed 0.

## Results

`results/lhqc_summary.csv` holds one row per run, with:

- authentication success rate and latency;
- packet delivery ratio and communication overhead;
- computational overhead and RSU / trust-root utilisation.
