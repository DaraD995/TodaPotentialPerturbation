# Perturbing the Toda potential towards Hénon–Heiles

Can the integrable Toda potential be perturbed to approximate the Hénon–Heiles (HH) potential?

$$V_{HH}=\tfrac12(x^2+y^2)+x^2y-\tfrac13y^3$$

$$V_T=\tfrac1{24}\left(e^{2y+2\sqrt3x}+e^{2y-2\sqrt3x}+e^{-4y}-3\right)$$

The two agree through third order in $(x,y)$; their difference $\Delta=V_{HH}-V_T$ starts at $-\tfrac12R^4$. Toda is integrable, so its tori have exact actions and angles. Writing

$$H_{HH}=H_T(\vec J)+\epsilon\,\Delta(\vec\theta_T,\vec J),\qquad \epsilon=1,$$

and applying canonical perturbation theory gives approximate HH tori, frequencies and surfaces of section, which are compared with numerically integrated HH orbits. The derivation is written out in the first-order torus notebook.

## Notebooks

| Notebook | Contents |
|---|---|
| [TodaHH_first_order_torus](TodaHH_first_order_torus.ipynb) | Derivation and construction of one first-order HH torus. Start here. |
| [TodaHH_minimal_diagnostics](TodaHH_minimal_diagnostics.ipynb) | Toda actions, angles and frequencies; resonances; first-order correction; sections and numerical checks |
| [TodaHH_second_order(1)](TodaHH_second_order%281%29.ipynb) | The same pipeline taken to second order |
| [TodaHH_expanded_sections](TodaHH_expanded_sections.ipynb) | Resonances and islands, wider section coverage, gap orbits |

## Recorded results

For one parent Toda torus at $E_{HH}\approx0.125$ ($u=0.65$), from the saved output of the second-order notebook:

| | First order | Second order |
|---|---|---|
| Spread of $H_{HH}$ over the torus | 5.23e-3 | 2.77e-3 |
| RMS normal-flow residual | 2.72e-2 | 1.45e-2 |
| Observed scaling of that residual with $\epsilon$ | about $\epsilon^2$ | about $\epsilon^3$ |

- The spread over the uncorrected Toda torus is 1.72e-2 (first-order notebook).
- In the second-order notebook, the normal-flow residual fell in all 55 HH tori that were constructed. Eight requested HH tori were rejected, all at energies of 0.08 and above.
- The approximation degrades with energy: the first-order RMS section distance, relative to $\sqrt{2E}$, grows from 1.2e-4 at $E=0.001$ to 5.9e-2 at $E=0.125$ (expanded-sections notebook).
- The constructed tori are regular loop tori only. They do not represent islands or chaotic orbits.

## Running

Requires Python 3 and:

```
pip install jupyterlab numpy scipy matplotlib contourpy
```

Run each notebook's cells in order. The first-order notebook is the quickest; the section integrations and action tables elsewhere take longest. Plots are saved in the notebooks.

Some saved outputs are stale: the import cells of the first-order and expanded-sections notebooks, and Checks 3 and 4 of the first-order notebook, hold errors from a session without NumPy installed or with earlier cells not run. The export cells at the end of expanded-sections were not run.

## Credits

The mathematics is the author's own. The simulation code was written with the help of Claude (Anthropic).
