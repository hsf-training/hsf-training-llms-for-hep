---
title: Building Sustainable Software
subtitle: From Prototype to Production
description: This tutorial discusses the transition from software prototype to production-ready software, focusing on sustainability and best practices.
---


AI-assisted coding tools have enabled the rapid development of software prototypes. Between the initial idea and a working
prototype, a developer can quickly iterate and test their concepts. However, the transition from prototype to production-ready
software requires a much more careful consideration on the long-term lifecycle of the software.

As a software project matures, it is important to consider the sustainability of the software. As introduced in the
book "Designing Data-Intensive Applications" [@kleppmann2017designing], sustainable software is software that is reliable, scalable and
maintainable:

- **Reliable**: The software should work correctly and consistently, even in the face of unexpected inputs or conditions, or human errors.

- **Scalable**: The software should be able to reasonably handle increasing amounts of load or data without significant performance degradation.

- **Maintainable**: Over time, many different people will work on the codebase. The software should be easy to understand, modify, and extend.

Covering these three aspects of software sustainability is a large topic, and this tutorial will focus on introducing some of the
key principles and best practices that can help developers build sustainable software when adopting AI-assisted coding tools.


## Guidelines for collaborative projects


## Software design principles

*Contributor: Prachi Vats*

When you ask an LLM to write an analysis script, it often produces a single function that reads a file, applies selection cuts, computes physics quantities, and prints or plots the result. That works for a quick prototype, but it is **hard to review, reproduce, and test**.

Turning a prototype into maintainable scientific software is not about splitting every line into its own function. It is about choosing **meaningful boundaries**:

1. **Separate scientific logic, data I/O, and orchestration:**
   - **Data I/O** reads files or formats output.
   - **Scientific logic** takes in-memory data and `return`s calculated values.
   - **Orchestration** connects them (e.g., `analyze_run(filepath, min_pt=25.0)`).
2. **Make assumptions and dependencies explicit:** Pass units, thresholds, and calibration factors as function arguments instead of hardcoding them or using global state. Reviewers can immediately see what the physics depends on.
3. **Know when *not* to split:** Do not create a separate function for a trivial one-liner used once (like `sum(pts) / len(pts)`) unless it enforces an important invariant (such as guarding against an empty selection) or represents a reusable domain concept.

### Example: Refactoring While Preserving Behavior

Suppose an LLM generated this prototype to read particle momenta `(px, py)` in GeV from a text file, select particles with transverse momentum $p_T > 25.0\text{ GeV}$, and print the mean $p_T$:

**Before (prototype):**
```python
import math


def analyze_run():
    pts = []
    with open("events.txt") as f:
        for line in f:
            px, py = map(float, line.split())
            pt = math.hypot(px, py)
            if pt > 25.0:
                pts.append(pt)
    print(f"Mean pT: {sum(pts) / len(pts):.2f} GeV")
```

To refactor this safely with an LLM, give **focused instructions** rather than asking it to "clean up the code":
> "Refactor `analyze_run` into: (1) a file-reading helper that returns `(px, py)` pairs, (2) a pure function `mean_selected_pt(momenta, min_pt=25.0)` that computes $p_T$ in GeV, applies `pt > min_pt`, and returns the mean (raising `ValueError` if no particles pass), and (3) a thin `analyze_run(filepath, min_pt=25.0)` wrapper. Keep the exact `>` comparison."

**After (refactored):**
```python
import math


def load_momenta(filepath):
    """Read (px, py) pairs in GeV from a whitespace-delimited text file.

    Each non-empty line must contain exactly two numeric values: px and py.
    """
    with open(filepath) as f:
        return [tuple(map(float, line.split())) for line in f if line.strip()]


def mean_selected_pt(momenta, min_pt=25.0):
    """Return mean pT (GeV) for particles with pT > min_pt."""
    selected = [
        pt for px, py in momenta if (pt := math.hypot(px, py)) > min_pt
    ]
    if not selected:
        raise ValueError("No particles passed the pT selection.")
    return sum(selected) / len(selected)


def analyze_run(filepath, min_pt=25.0):
    momenta = load_momenta(filepath)
    return mean_selected_pt(momenta, min_pt=min_pt)
```

Notice what we **did not** do: we did not split `math.hypot(px, py)` or `sum(selected) / len(selected)` into tiny one-line functions. `mean_selected_pt` is one cohesive scientific step with explicit assumptions (`min_pt=25.0` GeV, strict `>`). For valid inputs it preserves the prototype's scientific result, while the empty-selection `ValueError` is an intentional improvement over the prototype's division-by-zero behavior.

#### Verify Behavior & Review the LLM's Output
Before accepting an LLM refactor, **check it against a hand-calculated expected value** on a small input and inspect the diff for subtle mistakes (such as changing `>` to `>=`, or dropping empty-line handling):

```python
sample_momenta = [(3.0, 4.0), (18.0, 24.0), (24.0, 32.0)]  # pT: 5, 30, 40 GeV
assert mean_selected_pt(sample_momenta, min_pt=25.0) == 35.0
```

Because `mean_selected_pt` is pure and returns a value, this exact check can later be moved straight into `pytest`.

### Exercise: Reasoning About Design Choices

::::{admonition} Exercise: Refactor an AI-generated calibration script
:class: tip

An LLM wrote the following script to calibrate particle energies (in GeV) and count signal events:

```python
def count_signal():
    energies = [18.0, 22.5, 41.0, 15.0, 30.0]
    calibrated = [e * 1.05 for e in energies]
    signal = [e for e in calibrated if e >= 25.0]
    print("Signal events:", len(signal))
```

1. Identify the hidden assumptions and mixed responsibilities in `count_signal`.
2. Decide which functions you actually need (and what should **not** be split into its own function).
3. Prompt an LLM to refactor it, then write an `assert` check that verifies the refactored code matches the prototype's result (`2` signal events).

:::{admonition} Solution
:class: dropdown

**Design choices:**
- **Explicit assumptions:** The calibration factor (`scale=1.05`) and energy threshold (`threshold=25.0` GeV) should be parameters, not hardcoded.
- **Boundary:** Separating `apply_calibration` from `count_above_threshold` makes sense if calibration is reused or checked independently. Splitting `len(signal)` into its own function would be over-fragmentation.

```python
def apply_calibration(energies, scale=1.05):
    return [e * scale for e in energies]


def count_above_threshold(energies, threshold=25.0):
    return sum(1 for e in energies if e >= threshold)


# Verify against the prototype's behavior (18.0, 22.5, 41.0, 15.0, 30.0 -> 2 signal events)
raw = [18.0, 22.5, 41.0, 15.0, 30.0]
assert count_above_threshold(apply_calibration(raw, scale=1.05), threshold=25.0) == 2
```
:::
::::



## Maintainable code
