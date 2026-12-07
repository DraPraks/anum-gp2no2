# Best-fit polynomials for missing vibration readings

GP2, Question 2 fits degrees 2 through 9 to a natural cubic spline through ten training readings. The five backup readings are used only for evaluation.

- [Executed notebook](question2.ipynb) — the methods, tables, figures, operation counts, timings and answers to all five analysis questions.
- [Raw results](results/) — CSV tables and the two Matplotlib figures.

| File | Contents |
| --- | --- |
| [readings.csv](results/readings.csv) | The 10 training and 5 backup readings, labeled by split |
| [spline.csv](results/spline.csv) | Local cubic coefficients for each interval |
| [moments.csv](results/moments.csv) | Simpson moments on both grids and their absolute differences |
| [models.csv](results/models.csv) | Coefficients, integrated error, convergence, test error norm, conditioning, and median timings by degree |
| [predictions.csv](results/predictions.csv) | Each backup reading, its prediction, and absolute error for every degree |
| [flops.csv](results/flops.csv) | Build and evaluation operation counts by degree and stage |
| [timing_trials.csv](results/timing_trials.csv) | Five measured builds and five evaluation batches per degree, in nanoseconds. Each batch contains 100 calls predicting all five readings. |
| [spline_cost.csv](results/spline_cost.csv) | Shared spline build time and operation count |
| [polynomial_fits.png](results/polynomial_fits.png) | Eight fitted curves with the measured training and backup points |
| [test_errors.png](results/test_errors.png) | Absolute error by test time and error norm by degree |

## Run

From this folder, using Python 3.11 or later:

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyterlab question2.ipynb
```

Choose **Restart Kernel and Run All Cells**. The final cell runs the calculations and writes the CSVs and PNGs to `results/`. All input data are embedded. Timings vary between runs.

## Result

Degree 9 gives the smallest five-reading error norm (0.364958 mm). Degree 2 is the only fit to reach the prescribed gradient tolerance. Degrees 3–9 use the full 100,000 updates.

