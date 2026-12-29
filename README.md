# Basel_Problem
A short trigonometric proof of the Basel problem, ESTR2004 *Course Project* of Fall Semester, 2025.

## Overview

An essay presenting an elementary proof that

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$$

— the **Basel problem** — using only trigonometric inequalities, a recurrence
relation, and the squeeze theorem.

The proof strategy:

1. Trap the partial sums of the series between two trigonometric expressions
   using
   $$\frac{1}{\sin^2 x} - 1 < \frac{1}{x^2} < \frac{1}{\sin^2 x}, \quad 0 < x < \frac{\pi}{2}.$$
2. Evaluate the trigonometric sum $S_n = \sum_{k=1}^{2^n-1} \csc^2\!\left(\frac{\pi}{2}\cdot\frac{k}{2^n}\right)$
   exactly via the recurrence $S_n = 4S_{n-1} + 2$, giving
   $S_n = \frac{2}{3}(4^n - 1)$.
3. Apply the squeeze theorem as $n \to \infty$ to conclude
   $\sum 1/k^2 = \pi^2/6$.

## References

- Raymond Ayoub, "Euler and the zeta function," *The American Mathematical Monthly* 81(10):1067–1086, 1974.
- Bernhard Riemann, "On the number of primes less than a given magnitude," 1859.
- Sam Vandervelde, "Sneaky segments," in *Circle in a Box*, MSRI Mathematical Circles Library, ch. 9, pp. 101–106, 2009.
