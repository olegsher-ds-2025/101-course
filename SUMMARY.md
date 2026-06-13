# Repository Summary

## Overview

**101-course** is an educational repository teaching the Hugging Face ecosystem for machine learning practitioners. It covers the Hub, model debugging, and building interactive demos with Gradio.

- **Type:** Documentation / course content
- **License:** Apache 2.0
- **Target audience:** Python developers with basic ML knowledge

## Course Structure

| Chapter | Topic | Status |
|---------|-------|--------|
| 0 | Introduction & environment setup | Ready |
| 1 | The Hugging Face Hub — sharing models, model cards | Ready |
| 2 | Debugging and troubleshooting ML pipelines | Ready |
| 3 | Building ML demos with Gradio | Ready |

## Repository Layout

```
101-course/
├── README.md                  # Course overview and getting started guide
├── LICENSE                    # Apache 2.0
├── .gitignore                 # Python development exclusions
└── .github/
    └── workflows/
        ├── build_documentation.yml       # Builds docs on push to main
        ├── build_pr_documentation.yml    # Builds docs for PRs
        └── upload_pr_documentation.yml   # Publishes PR docs to Moon CI
```

Content lives under `chapters/en/` (referenced in CI workflows as `101-course/units/`).

## Tech Stack

- **Content format:** MDX (Markdown + JSX components)
- **Build system:** Hugging Face doc-builder (external service)
- **CI/CD:** GitHub Actions (3 workflows)
- **Dependencies (per chapter):** `transformers`, `datasets`, `huggingface_hub`, `gradio`

## Getting Started

```bash
# Option A — Google Colab (recommended for beginners)
# Open colab.research.google.com and install libs per chapter

# Option B — Local environment
python -m venv .venv
source .venv/bin/activate
pip install transformers datasets huggingface_hub gradio
```

Prerequisites: Python, basic ML concepts, a Hugging Face account.
