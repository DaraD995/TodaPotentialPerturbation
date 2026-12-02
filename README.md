# Perturbing the Toda potential towards Hénon–Heiles

Can the integrable Toda potential be perturbed to approximate the Hénon–Heiles (HH) potential?

$$V_{HH}=\tfrac12(x^2+y^2)+x^2y-\tfrac13y^3$$

$$V_T=\tfrac1{24}\left(e^{2y+2\sqrt3x}+e^{2y-2\sqrt3x}+e^{-4y}-3\right)$$

The two agree through third order in $(x,y)$; their difference $\Delta=V_{HH}-V_T$ starts at $-\tfrac12R^4$. Toda is integrable, so its tori have exact actions and angles. Writing

$$H_{HH}=H_T(\vec J)+\epsilon\,\Delta(\vec\theta_T,\vec J),\qquad \epsilon=1,$$

and applying canonical perturbation theory gives approximate HH tori, frequencies and surfaces of section, which are compared with numerically integrated HH orbits. The derivation is written out in the notebook.

## Notebook

[TodaHH_first_order_torus](TodaHH_first_order_torus.ipynb) derives and builds one first-order HH torus and checks it against real HH orbits.

## Recorded results

For one parent Toda torus ($E_T=0.13366$, $u=0.65$), with predicted HH energy 0.1259:

- The spread of $H_{HH}$ falls from 1.72e-2 over the Toda torus to 5.23e-3 over the first-order torus.
- First order captures about 75% of the true radial frequency shift and 84% of the angular one.
- The leftover spread scales as about $\epsilon^2$, as expected at first order.
- The largest action correction is 60% of $J_{HH,R}$, so first order is stretched at this energy.

## Running

Requires Python 3 and:

```
pip install jupyterlab numpy scipy matplotlib contourpy
```

Run the cells in order; it takes about a minute. Plots are saved in the notebook.

## Credits

The mathematics is the author's own. The simulation code was written with the help of Claude (Anthropic).
