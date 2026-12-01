# Interior-Point Method for Large-Scale L1-Regularized Least Squares
(Generative AI use disclosure: I wrote the algorithm and report by hand. AI was used for clarification, debugging, the wrapper functions, and generating this repo based on my local files.)

Final project for *Numerical Optimization* (MATH/EENG 521, Colorado School of Mines, 2026). I implemented the truncated Newton interior-point method of Kim, Koh, Lustig, Boyd and Gorinevsky (2007) from scratch, reproduced the paper's main results, and designed extra experiments to test where it works and where it breaks.

**Full write-up:** [`Optimization_Final_Project_Report.pdf`](Optimization_Final_Project_Report.pdf)

## Problem
Recover a sparse vector `x` from fewer measurements than unknowns (`y = Ax`, `m < n`, compressed sensing) by solving

minimize ‖Ax − y‖² + λ‖x‖₁

## Method
- Reformulated as a bound-constrained problem and solved with a log-barrier interior-point method.
- Newton steps computed approximately with preconditioned conjugate gradients (diagonal preconditioner), so `A` is only used through matrix-vector products.
- Stopping rule based on the duality gap.
- Compared against CVXPY.

## Experiments (`sparse_L1.ipynb`)
- Reproduction of the paper's sparse-recovery and computation-time results
- Recovery error vs. sparsity and vs. measurement ratio m/n
- Signals with variable spike magnitudes and clustered spikes
- Non-orthogonal `A`, and a smooth (non-sparse) signal as a stress test for the L1 assumption

Figures are in [`figures/`](figures/).

Example figure (solver computation time vs. problem size):

![computation time](figures/Fig%202%20-%20computation%20time.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook sparse_L1.ipynb
```

## Related
[`sparse-spike-deconvolution-l1`](../sparse-spike-deconvolution-l1) applies the same solver family to seismic deconvolution, a determined but ill-conditioned problem.
