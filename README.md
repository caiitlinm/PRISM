# PRISM

PRISM studies how frontier AI safety and governance frameworks evolve across labs and policy revisions, tracking shifts in obligations, capability/gating thresholds, and key definitions across Anthropic, xAI, OpenAI, and Google DeepMind. It pairs structured policy coding and statistical tests with side-by-side before-and-after wording comparisons to support reproducible quantitative and qualitative analysis.

## Repository Structure

```text
PRISM/
├── analysis/                  # Analysis scripts, exported excerpts (.txt/.csv), and metric breakdowns
├── corpus/                    # Input datasets, prompts, and reference materials
├── docs/                      # Methodology notes, rubrics, and project documentation
├── results/                   # Raw and aggregated model outputs
├── study/                     # Study design, protocols, and evaluation frameworks
├── run-plan-anthropic-xai.md  # Execution plan for Anthropic and xAI model runs
├── run-plan-openai-gdm.md     # Execution plan for OpenAI and Google DeepMind model runs
├── run_config.json            # Model parameters, endpoints, and evaluation settings
└── run_log.jsonl              # Structured logs of completed evaluation runs
