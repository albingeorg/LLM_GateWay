# LLM Gateway Experiment Notes

I used this notebook to experiment with an LLM gateway setup: routing requests, adding guardrails, and observing responses. The main walkthrough is in `llm_gateway_tutorial.ipynb`.

## What I explored

- How a gateway sits between the app and model providers
- How to apply policy checks and middleware to requests
- How to standardize prompts, messages, and outputs

## Prerequisites

- Python 3.10+ recommended
- A virtual environment
- Any required API keys set in your environment (see the notebook cells for details)

## Setup

1. Create and activate a virtual environment.
2. Install dependencies from `requirements.txt` or `pyproject.toml`.

## Run the notebook

Open the notebook and run cells in order:

- `llm_gateway_tutorial.ipynb`

## Repository contents

- `llm_gateway_tutorial.ipynb`: Main tutorial notebook
- `langchain_practice/`: Extra notebooks for LangChain fundamentals
- `requirements.txt`, `pyproject.toml`: Dependencies

## Notes

- If a cell fails due to a missing package, install it and restart the kernel.
- If you are on Windows, ensure the notebook uses the same virtual environment where you installed dependencies.
