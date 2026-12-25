# Rulkov map dynamics

Python scripts exploring the dynamics of the Rulkov map, a two-dimensional discrete-time model of spiking and bursting neurons. Undergraduate research at George Mason University, 2024.

![Basin of attraction for alpha = 25.0375 on a 350 x 350 grid](basin-of-attraction/basin_alpha25_350x350.png)

*Basin of attraction at α = 25.0375, σ = −4.38, μ = 0.25. Red initial conditions settle to the fixed point; blue ones end in another state.*

## The model

$$x_{n+1} = f(x_n, y_n), \qquad y_{n+1} = y_n - \mu (x_n + 1) + \mu\sigma$$

where $f(x, y)$ equals

- $\alpha / (1 - x) + y$ when $x \le 0$
- $\alpha + y$ when $0 < x < \alpha + y$
- $-1$ when $x \ge \alpha + y$

Here $x$ is the fast, voltage-like variable and $y$ is the slow one. In the scripts, `a` is α, `o` is σ and `u` is μ.

## What's here

| Folder | Question | Start with |
|---|---|---|
| [`spiking-bursting/`](spiking-bursting) | How do spikes and bursts change with σ and μ? | `spike_and_burst.py` |
| [`return-map/`](return-map) | What does the orbit look like in the (x, y) plane once transients die out? | `return_map.py` |
| [`bifurcation/`](bifurcation) | How does the long-term behaviour change as σ or α varies? | `bifurcation_sigma_x_and_y.py` |
| [`basin-of-attraction/`](basin-of-attraction) | Which initial conditions reach which final state? | `basin_alpha25_compute_and_plot.py` |

## Running the scripts

```bash
pip install -r requirements.txt
cd basin-of-attraction
python basin_alpha25_compute_and_plot.py
```

- Run each script from inside its own folder, because data files are read and written there.
- The scripts were written in Spyder. From a terminal, some need `plt.show()` added at the end to display the figure.
- `basin_alpha25_compute.py` and `basin_alpha25_compute_and_plot.py` ask for the x and y ranges and the grid size, and overwrite `basin_of_attraction_data.txt`.
- For each α, run the `_compute` script before the matching `_plot_from_data` script.
- Large grids are slow. Start with about 10 × 10.

## Reference

N. F. Rulkov, "Modeling of spiking-bursting neural behavior using two-dimensional map," *Phys. Rev. E* **65**, 041922 (2002). [doi:10.1103/PhysRevE.65.041922](https://doi.org/10.1103/PhysRevE.65.041922)
