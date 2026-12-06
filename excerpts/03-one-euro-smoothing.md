# 3. Why the cursor does not shake

**Why this part.** Raw head angles jitter. A fixed low-pass filter fixes the jitter and makes the cursor feel slow. The One Euro filter changes its cutoff with the speed of the signal: heavy smoothing when the head is still, light smoothing when it moves. This is the whole filter.

```python
    """
    One Euro Filter implementation for 1D signal smoothing.
    Specifically designed for real-time tracking signals.
    """
    def __init__(self, t0, x0, dx0=0.0, min_cutoff=0.1, beta=0.05, d_cutoff=1.0):
        self.min_cutoff = min_cutoff
        self.beta = beta
        self.d_cutoff = d_cutoff
        self.x_prev = x0
        self.dx_prev = dx0
        self.t_prev = t0

    def update_beta(self, new_beta):
        self.beta = new_beta

    def _smoothing_factor(self, t_e, cutoff):
        r = 2 * math.pi * cutoff * t_e
        return r / (r + 1)

    def _exponential_smoothing(self, a, x, x_prev):
        return a * x + (1 - a) * x_prev

    def __call__(self, t, x):
        t_e = t - self.t_prev
        t_e = max(t_e, 0.0001)

        # Filter the derivative
        a_d = self._smoothing_factor(t_e, self.d_cutoff)
        dx = (x - self.x_prev) / t_e
        dx_hat = self._exponential_smoothing(a_d, dx, self.dx_prev)

        # Filter the signal
        cutoff = self.min_cutoff + self.beta * abs(dx_hat)
        a = self._smoothing_factor(t_e, cutoff)
        x_hat = self._exponential_smoothing(a, x, self.x_prev)

        self.x_prev = x_hat
```

**What it shows**

- Two exponential smoothing passes: one on the derivative, one on the signal.
- The cutoff rises with the estimated speed, which is the entire idea of the filter.
- `beta` is exposed at runtime (`update_beta`), so the settings menu can change cursor feel without a restart.

*Source: the standard One Euro filter formulation by Casiez, Roussel and Vogel.*
