# **Optimal Power Flow: ED, DC-OPF and AC-OPF**

Economic dispatch (ED), DC optimal power flow (DC-OPF) and AC optimal power flow (AC-OPF) built in Python with Pyomo and cross-checked against PYPOWER. The project shows what transmission congestion costs and how it produces different electricity prices (locational marginal prices, LMPs) at different buses. The test case used in the notebooks is the PJM 5-bus system.

## **Key results**

***Table 1\.** ED, DC-OPF and AC-OPF compared on the PJM 5-bus case*

| Result | ED | DC-OPF | AC-OPF |
| ----- | ----- | ----- | ----- |
| Operating cost | \$14,810/h | \$17,479.90/h | \$17,551.89/h |
| Increase over ED | n/a | \+\$2,669.90/h (+18.0%) | \+\$2,741.89/h (+18.5%) |
| Network losses | not modelled | neglected | 5.19 MW |
| Binding line | none (no network) | Branch 6 (240 MW), 100% loaded | Branch 6 (240 MVA), 100% loaded |
| LMP range (\$/MWh) | 30.00 (one price) | 10.00 to 39.94 | 10.00 to 39.71 |
| Branch 6 shadow price | n/a | \$62.32/h per MW | \$61.31/h per MVA |

## **Comparison with PGLib baselines**

The same notebooks accept other PGLib networks (set `CASE`). Table 2 compares the Pyomo objectives with the [PGLib baseline objectives](https://github.com/power-grid-lib/pglib-opf/blob/master/BASELINE.md). Only linear-cost cases are included, since the models are linear-cost only.

***Table 2\.** Pyomo objective against the PGLib baseline (\$/h). Gap = (Pyomo − PGLib) / PGLib*

| Case | Buses | Off-nominal taps | Buses with shunts | DC-OPF Pyomo | DC-OPF PGLib | DC gap | AC-OPF Pyomo | AC-OPF PGLib | AC gap |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 5_pjm | 5 | 0 | 0 | 17,479.90 | 17,480 | 0.00% | 17,551.89 | 17,552 | 0.00% |
| 14_ieee | 14 | 3 | 1 | 2,051.53 | 2,051.5 | 0.00% | 2,178.50 | 2,178.1 | \+0.02% |
| 30_ieee | 30 | 4 | 2 | 7,506.48 | 7,472.8 | \+0.45% | no feasible solution | 8,208.5 | n/a |
| 39_epri | 39 | 11 | 0 | 136,816.16 | 136,890 | −0.05% | 138,460.61 | 138,420 | \+0.03% |
| 57_ieee | 57 | 15 | 3 | 34,772.95 | 34,773 | 0.00% | no feasible solution | 37,589 | n/a |
| 118_ieee | 118 | 9 | 14 | 93,152.38 | 93,101 | \+0.06% | 97,246.36 | 97,214 | \+0.03% |

PGLib objectives are given to five significant figures, so gaps below about 0.005% are rounding. "No feasible solution" means IPOPT, started from a flat voltage profile, reported a locally infeasible problem.

The gaps are a limitation of the basic network model, not a solver issue. The AC-OPF has no transformer taps, phase shifters or bus shunts, and the DC-OPF uses b = 1/x, which ignores line resistance. 

## **What is in this repo**

```
pyomo-optimal-power-flow/
├── README.md
├── requirements.txt
└── notebooks/
    ├── dc-opf.ipynb   # ED, DC-OPF, LMPs, shadow prices, PYPOWER validation (Pyomo + HiGHS)
    └── ac-opf.ipynb   # AC-OPF, losses, voltages, LMPs, ED/DC/AC comparison, PYPOWER validation (Pyomo + IPOPT)
```

Suggested reading order: `dc-opf` then `ac-opf`. Each notebook ends with an independent validation against PYPOWER.

## **Theory**

The notebooks cover implementation and results. The derivations live in two notes on my website:

* [ED, DC-OPF, and AC-OPF](https://vesuvius-khatiwada.super.site/ed-dc-opf-and-ac-opf): the three formulations, congestion, and how to read duals as LMPs and line shadow prices.
* [Optimization Foundations for Energy System Modelling](https://vesuvius-khatiwada.super.site/optimization-foundations-for-energy-system-modelling): convexity, Lagrangians, KKT conditions, and a hand-worked economic dispatch.

The full project write-up is on the [project page](https://vesuvius-khatiwada.super.site/economic-dispatch-dc-opf-and-ac-opf-on-the-pjm-5-bus-network).

## **How to run**

**Kaggle or Colab.** Upload the notebook and run it as is. The first cells install the dependencies (`pip install ...`, plus `idaes get-extensions` in the AC-OPF notebook).

**Locally.**

```sh
git clone https://github.com/vjkhtw/pyomo-optimal-power-flow.git
cd pyomo-optimal-power-flow
pip install -r requirements.txt
idaes get-extensions        # downloads IPOPT, needed for the AC-OPF notebook
jupyter notebook notebooks/dc-opf.ipynb
```

When running locally, comment out the dependency-install cells at the top of each notebook so the packages are not installed twice. The DC-OPF notebook only needs HiGHS (installed with `highspy`). The AC-OPF notebook needs IPOPT, which `idaes get-extensions` provides.

## **Limitations**

* Single-period formulation with linear generation costs; all generators available, zero minimum generation, no unit commitment, reserves or N−1 constraints.
* Basic network model: no transformer taps, phase shifters or bus shunts in the AC-OPF, and b = 1/x in the DC-OPF. Nothing changes on the 5-bus case, but larger PGLib networks differ from the baseline and the AC-OPF can fail to find a feasible solution (Table 2).
* The DC-OPF is lossless and applies line ratings as MW limits, so it ignores losses, reactive power and voltage constraints.
* AC-OPF is non-convex: agreement with PYPOWER shows both solvers reach the same local solution, not a global optimum.
* LMPs are model-derived prices, not actual PJM market prices.


## **Data**

The data come from the [IEEE PES Power Grid Library](https://github.com/power-grid-lib/pglib-opf) (PGLib-OPF, v23.07). The notebooks are tested mainly on `pglib_opf_case5_pjm`, based on F. Li and R. Bo, "Small Test Systems for Power System Economic Studies," IEEE PES General Meeting, 2010. The same analysis can be run on other cases from that repository by changing the case selection described inside each notebook, and Table 2 uses further PGLib v23.07 cases this way. Licensed CC BY 4.0.

## **Author**

Vesuvius Khatiwada, [portfolio](https://vesuvius-khatiwada.super.site/)
