# Best-fit polynomials for missing vibration readings

GP2, Question 2 fits degrees 2 through 9 to a natural cubic spline through ten training readings. The five backup readings are used only for evaluation.

- [Executed notebook](question2.ipynb) — the methods, tables, figures, operation counts, timings and answers to all five analysis questions.
- [Question 2 report](question2-report.pdf) — the results in a printable format.

## Run

From this folder, using Python 3.11 or later:

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyterlab question2.ipynb
```

Choose **Restart Kernel and Run All Cells**. The earlier cells define the data and functions. The final cell builds the reference, checks Simpson refinement, fits and benchmarks the models, prints the tables and draws both figures. All data are embedded. The saved notebook includes the outputs from a complete run. Repeated runs can give different timings.

## Result

Degree 9 gives the smallest five-reading error norm (0.364958 mm). Degree 2 is the only fit to reach the prescribed gradient tolerance. Degrees 3–9 use the full 100,000 updates.

The public report leaves space for the group name, member names, student IDs and signatures. Complete the cover on the group’s submission copy. This repository covers Question 2 of the assignment.
