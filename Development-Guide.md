# Development Guide

## Prerequisites

- Python 3.10+
- Poetry (package manager)
- For image generation: NVIDIA GPU (8GB+ VRAM) or Apple Silicon (optional)

## Quick Start

# Clone and install
git clone <repository-url>
cd ai-physio-assistant
poetry install --with dev

# Run tests
poetry run pytest

# Run pre-commit hooks
poetry run pre-commit run --all-files

# Image Generation
poetry run physio-generate-images --list            # List exercises
poetry run physio-generate-images --exercise chin_tuck
poetry run physio-generate-images --all --dry-run   # Preview prompts
poetry run physio-generate-images --all --preset cpu  # CPU mode

# AI Agent
poetry run physio-agent                             # Interactive chat
poetry run physio-agent --model gpt-4o              # Use OpenAI
poetry run physio-agent --model claude-sonnet       # Use Anthropic

# Adding a New Exercise
1.  Copy content/exercises/\_template.yaml
2.  Fill in details per content/CONTENT\_GUIDELINES.md
3.  Save in appropriate body region folder
4.  Add prompts in src/ai\_physio\_assistant/image\_generation/prompts.py
5.  Generate images: poetry run physio-generate-images --exercise <id>

# Code Style
-   **Type hints**: Required on all functions (enforced by mypy)
-   **Line length**: 100 characters
-   **Imports**: Sorted by isort (via ruff)
-   **Modern Python**: Use list\[str\] not List\[str\], str | None not Optional\[str\]

# Environment Variables
GOOGLE_API_KEY - Gemini API access
OPENAI_API_KEY - OpenAI API access
ANTHROPIC_API_KEY - Anthropic API access





