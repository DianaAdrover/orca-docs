# ORCA Docs

Documentation site for the ORCA specification and its core system implementations, built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Contents

- **ORCA Spec** — The core ORCA specification covering accounts, loans, parties, money movement, and documents.
- **Implementations**
  - **FCO** — ORCA implementation and wrapper (authentication, error handling) for FCO.
  - **SYMITAR** — ORCA implementation and wrapper for Symitar.

## Prerequisites

- Python 3.9+
- pip

## Getting Started

1. **Clone the repository**

   ```bash
   git clone <repo-url>
   cd orca-docs
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the development server**

   ```bash
   mkdocs serve
   ```

   The site will be available at [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Build

To generate the static site:

```bash
mkdocs build
```

Output will be in the `site/` directory.

## Project Structure

```
mkdocs.yml          # MkDocs configuration
requirements.txt    # Python dependencies
docs/
  ORCA-spec/        # ORCA specification docs
  implementations/
    FCO/            # FCO ORCA implementation & wrapper docs
    SYMITAR/        # Symitar ORCA implementation & wrapper docs
```

