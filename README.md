# From crowds and memories to worst-case decisions

An educational desktop app on statistical mechanics and what it teaches about learning and robust decisions:
from a magnet making up its mind, to spin glasses, to Hopfield networks that store memories, to the worst case
over a relative-entropy (KL) ball and the Parisi-type formula that computes it. Every idea comes with a live
simulation, every technical word opens a short explanation with its formula, and every section ends with two
or three references.

![Spin glasses](docs/spin-glasses.png)

## The sections

Each section opens with what we saw so far, what changes now, and the question it answers.

1. **What is a statistical-mechanics system?** Many simple parts, an energy, noise; energy and entropy
   demos; free energy as an optimisation.
2. **Order: Curie–Weiss.** A crowd makes up its mind on its own: phase transition, free-energy landscape,
   hysteresis.
3. **Disorder: spin glasses.** Random signs and frustration; SK (two replicas, Max-Cut) and the REM
   (freezing, the entropy budget).
4. **Memory: Hopfield networks.** Storage and retrieval; the same network as a restricted Boltzmann
   machine; storage capacity and what is still open.
5. **Robust decisions.** The worst case over a KL ball is a Gibbs tilt of the data; with mean–variance
   risk the sup becomes a Parisi-type inf over (q, m), checked live against a direct solution.
   - **5.1 Case study**: robust portfolios on 28 years of US stock prices, in plain words.
   - **5.2 Live**: today's portfolios and a virtual $10,000, from the latest prices (needs internet).

| | |
|---|---|
| ![Curie–Weiss](docs/curie-weiss.png) | ![Hopfield networks](docs/hopfield.png) |
| ![Robust decisions](docs/robust.png) | |

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[live,test]"
python -m spinglass_tour.app
pytest                          # 92 checks: simulations, the duality, every section of the app
```

Python 3.9 or later; the app uses PySide6 (Qt) and pyqtgraph. Section 5.2 downloads prices from Yahoo Finance;
the virtual $10,000 starts at the close of 14 October 2026 (`paper_trading/virtual_portfolio.json`; delete the
file to start a new one from the latest close).

## What is inside

```
src/spinglass_tour/   app/                     the desktop app, one file per section (s1_ ... s5_)
                      spinglass.py             Curie-Weiss, SK, REM and Hopfield simulations
                      model.py, gibbs.py, dual.py, primal.py   the sup (over measures) and the Parisi-type inf
                      dro.py, backtest.py      worst cases on data and the robust portfolio (section 5)
                      live.py                  prices and the virtual $10,000 (section 5.2)
                      data/                    stock prices (PyPortfolioOpt test data, MIT)
results/backtest/     the case-study results shown in section 5.1
tests/
```

## Related projects

- [**EVaRia**](https://github.com/zahi-glitch/kl-dro-spin-glass): the risk models built on these ideas, as a
  product: exact model-risk bounds on VaR and ES, credit rare-event simulation, robust portfolios, an
  interactive app and a live paper-trading robot.
- [**Quantitative risk primer**](https://github.com/zahi-glitch/quant-risk-primer): the finance background in
  five notebooks on real data, with exercises.

## References

- N. Kistler, M. A. Schmidt, G. Sebastiani, *On the REM approximation of TAP free energies*,
  J. Phys. A: Math. Theor. **56** (2023) 294001. [arXiv:2212.11718](https://arxiv.org/abs/2212.11718)
- G. Sebastiani, M. A. Schmidt, *On the GREM approximation of TAP free energies*,
  J. Phys. A: Math. Theor. **57** (2024) 335206. [arXiv:2401.13507](https://arxiv.org/abs/2401.13507)
- Each section of the app lists its own further reading: Bovier; Friedli and Velenik; Mézard, Parisi and
  Virasoro; Panchenko; Hopfield; Amit, Gutfreund and Sompolinsky; and others.

Educational project. The portfolio sections are illustrations, not investment advice.
