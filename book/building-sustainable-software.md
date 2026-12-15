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

If you ask an LLM to write an analysis script in a single prompt, it quickly produces one large function that reads a file, applies selection cuts, computes physics quantities, and prints or plots the result. That works for a quick prototype, but a large codebase generated in a single shot is **difficult to review, reproduce, and test**.

To make AI-assisted scientific code easier to maintain, we use **modularity**: organizing a program into distinct, self-contained functions where each one has a clear job. Think of a restaurant where cooking, billing, and delivery are separate roles—the person handling payments does not need to prepare the food. In code, mixing file reading, physics calculations, and output into one function means changing one part risks breaking everything else, and you cannot check the math without running the whole script. At the same time, modularity does **not** mean turning every single line into its own function—it means choosing meaningful boundaries.

Three practical design principles help you turn a prototype into modular, testable code:

1. **Separate data I/O, scientific logic, and orchestration:**
   - **Data I/O** (input/output) handles reading event files from disk or printing and plotting results.
   - **Scientific logic** performs the physics calculations and selection cuts on in-memory data, returning a result without touching files or printing.
   - **Orchestration** is the top-level function that connects data I/O and scientific logic in the right order.
2. **Make assumptions and dependencies explicit:** Pass units, selection cuts (such as a minimum $p_T$ requirement), and calibration factors as function arguments rather than hardcoding them or relying on **global state** (module-level variables defined outside functions, like a shared price list on a shop wall that any part of the program can read or change). Explicit arguments let reviewers see immediately what a calculation depends on, and let you reuse the same function for different datasets or cuts.
3. **Avoid unnecessary fragmentation:** Do not wrap a trivial one-line operation (like `math.hypot(px, py)` or `sum(selected) / len(selected)`) in its own helper function unless it is reused in multiple places or enforces an important rule.

### Example: Refactoring While Preserving Scientific Results

Suppose an LLM generated this prototype to read particle momenta `(px, py)` in GeV from `events.txt`, apply a selection cut of $p_T > 25.0\text{ GeV}$, and print the mean $p_T$:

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

To refactor this safely with an LLM, give **focused instructions** instead of asking it to "clean up the code":
> "Refactor `analyze_run` into: (1) `load_momenta(filepath)` to read `(px, py)` pairs in GeV, (2) `mean_selected_pt(momenta, min_pt=25.0)` to compute $p_T$, apply the strict `pt > min_pt` cut, and return the mean (raising `ValueError` if no particles pass), and (3) `analyze_run(filepath, min_pt=25.0)` to call both, print the same formatted `Mean pT` line, and return the mean."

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
    selected = []
    for px, py in momenta:
        pt = math.hypot(px, py)
        if pt > min_pt:
            selected.append(pt)
    if not selected:
        raise ValueError("No particles passed the pT selection.")
    return sum(selected) / len(selected)


def analyze_run(filepath="events.txt", min_pt=25.0):
    momenta = load_momenta(filepath)
    mean_pt = mean_selected_pt(momenta, min_pt=min_pt)
    print(f"Mean pT: {mean_pt:.2f} GeV")
    return mean_pt
```

Each function now has a clear role:
- `load_momenta()` handles **data I/O** (reading the file).
- `mean_selected_pt()` handles **scientific logic** and returns a number, making it easy to test with in-memory data.
- `analyze_run()` handles **orchestration**, printing the exact same formatted output as the prototype while also returning `mean_pt` for reuse.

We intentionally did **not** create separate helper functions for `math.hypot()` or `sum() / len()`, because `mean_selected_pt()` already forms one cohesive scientific step. For valid inputs, this refactor preserves the prototype's scientific result and printed output; for an empty selection, raising `ValueError` is an intentional improvement over the prototype's `ZeroDivisionError`.

#### Verify Behavior & Review the LLM's Output
Just as you would check a bill before handing it to a customer, **check an LLM refactor against a hand-calculated expected value** on a small input and inspect the diff for subtle mistakes (such as changing `>` to `>=`, or dropping empty-line handling):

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
3. Prompt an LLM to refactor it so the scientific logic is separate, the orchestration function still prints `"Signal events: 2"`, and an `assert` check verifies the numerical result.

:::{admonition} Solution
:class: dropdown

**Design choices:**
- **Explicit assumptions:** The calibration factor (`scale=1.05`) and minimum energy cut (`min_energy=25.0` GeV) should be parameters, not hardcoded.
- **Boundary:** Separating `apply_calibration` from `count_above_cut` makes sense if calibration is reused or checked independently, while `count_signal` acts as the orchestration layer that prints the user-facing output. Splitting `len(signal)` into its own function would be over-fragmentation.

```python
def apply_calibration(energies, scale=1.05):
    return [e * scale for e in energies]


def count_above_cut(energies, min_energy=25.0):
    return sum(1 for e in energies if e >= min_energy)


def count_signal(energies, scale=1.05, min_energy=25.0):
    calibrated = apply_calibration(energies, scale=scale)
    n_signal = count_above_cut(calibrated, min_energy=min_energy)
    print("Signal events:", n_signal)
    return n_signal


raw = [18.0, 22.5, 41.0, 15.0, 30.0]
assert count_signal(raw, scale=1.05, min_energy=25.0) == 2
```
:::
::::

**Takeaway:** Good modular design is about separating data I/O, scientific logic, and orchestration with explicit assumptions—giving you clean functions that are easy to review, verify, and test.



## Maintainable code
