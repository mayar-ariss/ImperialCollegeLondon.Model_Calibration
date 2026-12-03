# Water Labyrinth: hydraulic model calibration with sequential convex programming

Code for the article [**Water Labyrinth: Hydraulic Model Calibration using Sequential Convex Programming**](https://medium.com/@mayar.ariss/water-labyrinth-539d265d3f1d) (Mayar Ariss, Medium, January 2024).

The work builds on the course materials and code by [Bradley Jenks](https://github.com/bradleywjenks) for the Imperial College London modules CIVE 70019 and CIVE 70057 ([bradleywjenks/CIVE_70019_70057](https://github.com/bradleywjenks/CIVE_70019_70057)): the network models, the datasets, the helper functions in `functions/` and the structure of the calibration exercise are his.

The notebook calibrates the hydraulic model of EXNING, a district metered area (DMA) in Anglian Water's distribution network, against four days of hourly pressure-head measurements from 14 sensors. It estimates the pipes' Hazen–Williams roughness coefficients by sequential convex programming (SCP): a sequence of convex approximations of the non-convex calibration problem, each solved with CVXPY inside an adaptive trust region. Work done at InfraSense Labs, Imperial College London.

## Contents

| Path | What it is |
| --- | --- |
| `hydraulic_model_calibration.ipynb` | The analysis: preliminary evaluation of the uncalibrated model, then calibration without pipe grouping, with pipe grouping, with free valve coefficients, and with Lasso and ridge regularisation. |
| `functions/` | Helper functions for loading networks and solving hydraulics, from the course code by Jenks (2023). |
| `networks/exning.inp` | EPANET model of the EXNING DMA. |
| `parameter_estimation/exning_coursework_dataset.npy` | Loading conditions (demands, reservoir heads) and head measurements, December 2019. The `.mat` file holds the same data for MATLAB. |
| `networks/stkl.inp`, `parameter_estimation/stkl_coursework_dataset.npy` | A second network and dataset from the course materials; the notebook does not use them. |

## Running it

The notebook was run with Python 3.8. From the repository root:

```bash
pip install -r requirements.txt
jupyter notebook hydraulic_model_calibration.ipynb
```

`scikit-sparse` needs the SuiteSparse library (for example `apt install libsuitesparse-dev` or `conda install -c conda-forge scikit-sparse`). The calibration uses the ECOS solver, which recent CVXPY versions no longer install by default, so it is listed separately.

## Credits

- Jenks, B. (2023). *CIVE 70019/70057* [Source code]. GitHub. https://github.com/bradleywjenks/CIVE_70019_70057. The EXNING data describe Anglian Water's network.
- Hydraulic simulation uses [WNTR](https://github.com/USEPA/WNTR) (Klise et al., 2017) and optimisation uses [CVXPY](https://www.cvxpy.org/).

## Licence

No licence is given. The course materials this repository builds on are published without a licence, so their authors keep all rights to them.
