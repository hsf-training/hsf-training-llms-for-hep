# LLM output validation
LLMs can produce incorrect results due to wrong setup or hallucination.
This chapter will focus on how to detect and measure the mistakes and incorrect code (instructions) produced by the agent.

## Hallucination and uncertainty
Many LLMs, especially small models, don't know the information about the high-energy physics domain, older codes, or algorithms well. This forces them to make mistakes and introduce factual incorrectness. Such mistakes can be caught by measuring the uncertainty level of the model's output.
For example, semantic entropy {cite}`kuhn2023semantic`, one of the possible uncertainty quantification methods, can be calculated using the algorithm below:

### Algorithm: compute semantic entropy

**Inputs:**
- $x$: Prompt text
- $\mathcal{M}$: Generation model (LLM)
- $\text{NLI}$: Bidirectional entailment classifier
- $N$: Number of sampled generations
- $T$: Sampling temperature ($T > 0$)

**Output:**
- $\text{SE}(x)$: Semantic Entropy score (scalar)

---

#### Step 1: Sample Generations
1. Initialize sample set $S \leftarrow \emptyset$.
2. **For** $i = 1$ **to** $N$ **do**:
   a. Sample sequence $s_i \sim \mathcal{M}(\cdot \mid x, T)$.
   b. Compute joint log-likelihood:
      $$\log P(s_i \mid x) = \sum_{t} \log P(\text{token}_t \mid x, \text{token}_{<t})$$
   c. Add to sample set: $S \leftarrow S \cup \{(s_i, \log P(s_i \mid x))\}$.

---

#### Step 2: Construct Semantic Equivalence Clusters
1. Initialize empty set of clusters $C \leftarrow \emptyset$.
2. **For** each sequence $s_i \in S$ **do**:
   a. $\text{Matched} \leftarrow \text{False}$
   b. **For** each cluster $c_k \in C$ with representative $s_{\text{rep}}$ **do**:
      - **If** $\text{NLI}(s_i \to s_{\text{rep}}) = \text{ENTAILMENT}$ **and** $\text{NLI}(s_{\text{rep}} \to s_i) = \text{ENTAILMENT}$ **then**:
        - $c_k \leftarrow c_k \cup \{s_i\}$
        - $\text{Matched} \leftarrow \text{True}$
        - **break**
   c. **If** $\text{Matched} = \text{False}$ **then**:
      - Create new cluster $c_{\text{new}} \leftarrow \{s_i\}$
      - $C \leftarrow C \cup \{c_{\text{new}}\}$

---

#### Step 3: Estimate Cluster Probabilities
1. Compute denominator $Z$:
   $$Z = \sum_{i=1}^N \exp(\log P(s_i \mid x))$$
2. **For** each cluster $c_k \in C$ **do**:
   $$P(c_k) = \frac{1}{Z} \sum_{s_i \in c_k} \exp(\log P(s_i \mid x))$$

---

#### Step 4: Calculate Semantic Entropy
1. Initialize $\text{SE}(x) \leftarrow 0$.
2. **For** each cluster $c_k \in C$ **do**:
   - **If** $P(c_k) > 0$ **then**:
     $$\text{SE}(x) \leftarrow \text{SE}(x) - P(c_k) \log P(c_k)$$
3. **Return** $\text{SE}(x)$

As a small illustration of Step 4, suppose the sampled generations were grouped into two semantic clusters, and the cluster probabilities estimated in Step 3 are $P(c_1) = 0.8$ and $P(c_2) = 0.2$. These are likelihood-weighted probabilities normalized over all samples, not the fraction of samples that landed in each cluster. The semantic entropy is then:

$$\text{SE}(x) = -\left(0.8 \ln 0.8 + 0.2 \ln 0.2\right) \approx 0.5004 \text{ nats}$$

(about $0.722$ bits if the logarithm is taken base 2). This example illustrates only the entropy calculation, not the sampling and clustering steps above.

## Code validation: tool calling
One popular way to validate produced code is to use an external tool for that.
This is a straightforward approach because it does not require preparing tests or specifying conditions.
Static code analysis inspects the code and checks for problems such as undefined names, unused imports, or syntax errors.

```python
code_produced_by_llm = '''
import numpy as np

# The LLM forgot to define or import this function
mass = compute_invariant_mass(p1, p2)
'''

# Validation step:
import io
from pyflakes import api, reporter

stdout_buf = io.StringIO()
stderr_buf = io.StringIO()
rep = reporter.Reporter(stdout_buf, stderr_buf)

warnings = api.check(code_produced_by_llm, filename="<string>", reporter=rep)

stdout_output = stdout_buf.getvalue()
stderr_output = stderr_buf.getvalue()
```

In case the developer wants to inspect the structural context and dependencies, then one might use the abstract syntax tree parser. For example, the `ast` module can collect the modules that a piece of generated code imports, which helps check whether the code depends only on what the task requires:

```python
import ast

tree = ast.parse(code_produced_by_llm)
modules = set()
for node in ast.walk(tree):
    if isinstance(node, ast.Import):
        modules.update(alias.name for alias in node.names)
    elif isinstance(node, ast.ImportFrom) and node.module:
        modules.add(node.module)
print(sorted(modules))
```

## Code validation: LLM as a judge
Another popular technique for validating produced code is to use a second LLM, commonly called an LLM-as-a-judge {cite}`zheng2023judging`. The first model produces the code and the second reviews it, forming a producer-verifier loop.

A judge can give more useful feedback than a static tool, but it is not guaranteed to be correct: judges can reject valid code and can show biases such as position, verbosity, and self-enhancement effects {cite}`zheng2023judging`. One way to reduce the impact of wrong judgments is to add a guardrail, for example by estimating the uncertainty or hallucination rate and branching on it with an if-else statement, so that low-confidence cases are handled differently.

A minimal judge prompt states the original task, shows the generated code, lists the review criteria, and asks for a verdict (such as accept, revise, or reject) together with reasons.
