# Setup

:::{admonition} Overview
:class: note
This page describes what learners need to install and configure as they work
through the module.

If you are a contributor building or editing the textbook itself rather than
taking the course, follow the build instructions in the repository's
[README](https://github.com/hsf-training/hsf-training-llms-for-hep/blob/main/README.md)
instead.
:::

## Prerequisites by course stage

You do **not** need to install everything before starting:

- **Early chapters (*Introduction*, *Prompt Engineering*, and *LLM output validation*):** Can be followed with a web browser and a browser-based AI chat assistant—no local Python packages required.
- **Local Python exercises:** Require **Python 3.11 or newer** and an isolated virtual environment is strongly recommended.
- **Toolkit chapters:** Require **Git** (`git`), a Unix-style terminal (`bash` or `zsh`), the Toolkit Python packages, and a terminal-based coding agent.
- **Windows users:** For the Toolkit material, we recommend **WSL2 (Ubuntu)** so that shell commands, virtual environments, and terminal coding agents work identically to macOS and Linux. Native PowerShell or Git Bash also work for Python steps, with minor differences noted in troubleshooting.

You do **not** need JupyterLab, Jupyter Book, or Node.js to follow the course as a learner.

## Set up a Python environment

An isolated virtual environment is strongly recommended so the course packages stay separate from your system Python. You can use `venv` + `pip` or Conda.

### Option A: `venv` + `pip` (default)

If Python 3.11+ is already installed, create and activate a virtual environment in your working directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On native Windows PowerShell (outside WSL2), activate with `.venv\Scripts\Activate.ps1`.

### Option B: Miniforge (alternative)

If you do not have Python 3.11+ installed, or prefer Conda environments on Windows or a shared cluster, install [miniforge](https://github.com/conda-forge/miniforge) and create a dedicated environment:

```bash
conda create -n llm-hep python=3.11 -y
conda activate llm-hep
```

## Install Toolkit Python packages

When you reach the **Toolkit** section, activate your environment and install the Python packages used in the exercises:

```bash
pip install uproot awkward hist numpy pytest
```

:::{admonition} Note on `requirements.txt`
:class: note
Do **not** run `pip install -r requirements.txt` as a learner. That file in the repository root lists `jupyter-book` and related packages needed only by contributors building the website.
:::

## AI coding assistants

### Browser-based AI chat (early chapters)

A browser-based AI chat (such as ChatGPT, Claude, or an institutional assistant) is sufficient for the early chapters.

### Terminal coding agents (Toolkit chapters)

The Toolkit exercises use a terminal-based coding agent. We use **[OpenCode](https://opencode.ai/docs/)** as our primary example (though tools such as Claude Code or Codex also work):

```bash
# macOS, Linux, or Windows WSL2
curl -fsSL https://opencode.ai/v2/install | bash
```

After installing, launch `opencode` inside a project directory and use `/connect` and `/models` to choose a provider (an API key, a supported subscription, or a local model such as Ollama). See the [OpenCode documentation](https://opencode.ai/docs/) and [provider guide](https://opencode.ai/docs/providers/) for platform-specific options and current setup details.

### Getting started for free

If you already pay for an LLM provider (a ChatGPT, Claude or Gemini subscription, or API credits), use it with whichever harness you prefer: most of them can be connected to several providers, and the exercises do not depend on a particular one. If you don't have one yet, the following options let you follow the course without paying. Free offers change often, so check the current terms and limits before you sign up.

- **[Codex](https://developers.openai.com/codex/):** OpenAI's terminal agent. Codex is included in the free ChatGPT plan, with lower usage limits than the paid plans. Install it (for example with `npm install -g @openai/codex`), run `codex` in a project directory, and sign in with your ChatGPT account.
- **[OpenCode Zen](https://opencode.ai/docs/zen/):** OpenCode's own model gateway always offers a few models for free. Run `/connect`, choose *OpenCode Zen*, and pick a model marked *Free* with `/models`. The list of free models changes often, and some of them are offered for a limited time in exchange for collecting usage data, so check the terms of the model you pick.
- **[GitHub Copilot](https://github.com/features/copilot):** the Copilot Free plan includes a small monthly allowance for chat and agent requests. Verified students get the free Copilot Student plan, and verified teachers can get Copilot Pro for free, through [GitHub Education](https://github.com/education). Use it with GitHub's [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli), or connect it to OpenCode with `/connect`.
- **Free API keys:** [OpenRouter](https://openrouter.ai/models?q=free) (models marked *free*) and the [Gemini API](https://aistudio.google.com/) both offer API keys that you can use from OpenCode without a credit card, but their daily request limits are tight for agentic work, and free-tier prompts may be used for training.
- **Claude:** Anthropic also has a free plan, but it only covers the Claude apps (web, desktop and mobile). Claude Code requires a paid plan or API credits.

**If you are at a US university**, you likely qualify for free access to the LLMs hosted by the [National Research Platform (NRP)](https://nrp.ai/documentation/userdocs/ai/llm-managed/). The NRP serves a rotating catalog of open-weights models through an OpenAI-compatible API, which works with OpenCode and other harnesses that accept a custom provider. Access is organized in namespaces (projects): ask your PI or manager to request a namespace with LLM access for your group and to add you to it. Once you are a member, log in to [nrp.ai](https://nrp.ai) with your institutional account, create a token at [nrp.ai/llmtoken](https://nrp.ai/llmtoken), and use `https://ellm.nrp-nautilus.io/v1` as the base URL. The [API access page](https://nrp.ai/documentation/userdocs/ai/llm-managed/api-access/) has examples, and the [overview](https://nrp.ai/documentation/userdocs/ai/llm-managed/) lists the fair-use limits.

**Self-hosted models** are the other free option, if you have the hardware: the model runs on your own machine (or a GPU node you have access to), so your code never leaves it. [Ollama](https://ollama.com/) is the easiest way to start: it downloads and serves open-weights models with a single command, and OpenCode, Codex and Claude Code can all connect to it. [Unsloth](https://unsloth.ai/docs/) publishes quantized versions of the open-weights models and step-by-step guides for running them with [llama.cpp](https://github.com/ggml-org/llama.cpp) and connecting them to [OpenCode](https://unsloth.ai/docs/integrations/opencode), [Claude Code](https://unsloth.ai/docs/basics/claude-code) or [Codex](https://unsloth.ai/docs/basics/codex). Keep your expectations modest: the models that fit on a laptop are noticeably weaker as agents than the hosted ones, and agents need a long context window, so set it explicitly instead of relying on the default. They are still enough to try things out.

:::{admonition} Free does not mean private
:class: warning
Free plans and promotional models may use your prompts and code to train future models. Before you point an agent at unpublished analysis code or data, check the provider's data policy and your experiment's or institution's rules on AI tools.
:::

:::{admonition} Credential safety
:class: warning
Do not paste secrets or API keys into prompts, and never commit them to Git or tracked repository files (`opencode.json`, `AGENTS.md`, or notes files). Avoid giving an agent unnecessary access to SSH credential files or grid proxy credentials (`x509up_*`), and never print, log, or include secrets in generated or tracked files.
:::

## Verify OpenCode connectivity

After connecting OpenCode to a model/provider, send a simple prompt:

> Say hello in one sentence.

If you receive a response, OpenCode is communicating with the configured model/provider. The later Toolkit chapters will cover more involved coding-agent workflows.

## Verify your setup

### Baseline check (local Python exercises)

```bash
python --version   # expect 3.11 or newer
```

### Toolkit check (before starting the Toolkit section)

With your virtual environment activated:

```bash
git --version
pytest --version
python -c "import uproot, awkward, hist, numpy; print('Toolkit packages OK')"
```

If you installed OpenCode for the Toolkit exercises, also check:

```bash
opencode --version
```

:::{admonition} Trouble installing?
:class: dropdown
- **Installed `jupyter-book` or `ModuleNotFoundError: No module named 'uproot'`:** You likely ran `pip install -r requirements.txt` instead of `pip install uproot awkward hist numpy pytest`. Run the Toolkit `pip install` command inside your active learner environment.
- **Packages missing after opening a new terminal:** Reactivate your environment first (`source .venv/bin/activate`, `conda activate llm-hep`, or `.venv\Scripts\Activate.ps1` on Windows PowerShell).
- **Windows shell or symlink errors:** Bash heredoc snippets (`cat <<'EOF'`) and symlinks (`ln -s`) in the Toolkit exercises expect a Unix shell. Use **WSL2 (Ubuntu)**, or use Git Bash for Python/Git steps and enable `core.symlinks` if needed.
- **Shared HEP clusters (e.g., `lxplus` or CVMFS):** Do not install packages into the system or CVMFS Python. Create `.venv` in a writable user or work directory (`python3 -m venv ~/venvs/llm-hep`), or use a `miniforge` environment in your own space.
:::
