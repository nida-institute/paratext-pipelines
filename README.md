# Paratext Pipelines

LLMFlow pipelines for working with Paratext Scripture translation projects.

## Features

- **Back-translation** — Automated back-translation with language-aware prompts
- **Multi-project comparison** — Semantic comparison across 3+ translation projects
- **Metadata extraction** — Bulk metadata queries across multiple projects
- **Language reports** — Generate reports with project language information

## Prerequisites

1. **LLMFlow installed** — This repo uses LLMFlow as its pipeline engine:
   ```bash
   # Install LLMFlow
   pip install llmflow
   # Or use the standalone binary from https://github.com/nida-institute/LLMFlow/releases
   ```

2. **Paratext projects directory** — Set the environment variable:
   ```bash
   export PARATEXT_DIR="/path/to/your/paratext/projects"
   ```

   For network shares (e.g., SMB):
   ```bash
   export PARATEXT_DIR="/Volumes/WindowsShare/My Paratext 9 Projects"
   ```

3. **OpenAI API key** (for LLM steps):
   ```bash
   export OPENAI_API_KEY="your-api-key"
   ```

## Pipelines

### Back-Translation

Automated back-translation of Scripture books with language-aware prompting:

```bash
llmflow run pipelines/backtranslation.yaml \
  --project_name "cebAPDv4" \
  --book "LUK"
```

**Features:**
- Automatically extracts language info from Scripture Burrito metadata
- Generates context-aware back-translation prompts
- Supports all USFM book codes

### Multi-Project Comparison

Compare the same passage across 3 or more translations:

```bash
llmflow run pipelines/multi-project-comparison.yaml \
  --project_a "ProjectA" \
  --project_b "ProjectB" \
  --project_c "ProjectC" \
  --passage "LUK 1"
```

**Output:** Semantic analysis highlighting translation differences, lexical choices, and theological implications.

### Language Report

Generate a report listing language information for multiple projects:

```bash
llmflow run pipelines/language-report.yaml \
  --projects "ProjectA,ProjectB,ProjectC"
```

**Output:** Markdown table with project names, language names, ISO codes, and metadata sources.

## Project Structure

```
paratext-pipelines/
├── README.md                 # This file
├── pipelines/
│   ├── backtranslation.yaml
│   ├── multi-project-comparison.yaml
│   └── language-report.yaml
├── prompts/
│   ├── backtranslation.gpt
│   ├── semantic-comparison.gpt
│   └── ...
└── outputs/                  # Generated outputs (gitignored)
```

## How it Works

Pipelines use LLMFlow's Paratext support:

- **`load_project_file()`** — Loads metadata files (Scripture Burrito `metadata.json`, Paratext `Settings.xml`)
- **`load_usfm_book()`** / **`load_usfm_passage()`** — Loads Scripture text in USJ (JSON) or USX (XML) format
- **`list_usfm_books()`** — Lists all books in a project

See [LLMFlow documentation](https://github.com/nida-institute/LLMFlow/blob/main/docs/llmflow-language.md) for details.

## Examples

All pipelines support common Paratext project patterns:

```yaml
variables:
  paratext_dir: "${PARATEXT_DIR}"   # Set once
  project_name: "YourProject"
  book: "LUK"

steps:
  # Load metadata
  - name: load_metadata
    function: load_project_file
    inputs: {base_dir: "${paratext_dir}", project_name: "${project_name}", file: "metadata.json"}
    outputs: [metadata]

  # Load Scripture
  - name: load_scripture
    function: load_usfm_book
    inputs: {base_dir: "${paratext_dir}", project_name: "${project_name}", book: "${book}", format: "usj"}
    outputs: [scripture]

  # Process with LLM
  - name: analyze
    type: llm
    model: gpt-4o
    prompt: prompts/your-prompt.gpt
    inputs:
      language: "${metadata.languages[0].name.en}"
      text: "${scripture}"
```

## Contributing

Add new pipelines to `pipelines/` and prompt templates to `prompts/`. Follow the naming convention:
- Pipelines: `descriptive-name.yaml`
- Prompts: `descriptive-name.gpt`

## License

Same as LLMFlow core (see [LICENSE](https://github.com/nida-institute/LLMFlow/blob/main/LICENSE))

## Resources

- [LLMFlow Documentation](https://github.com/nida-institute/LLMFlow/tree/main/docs)
- [Scripture Burrito Specification](https://docs.burrito.bible/)
- [USFM 3.0 Specification](https://ubsicap.github.io/usfm/)
- [LLMFlow USFM Support Design](https://github.com/nida-institute/LLMFlow/blob/main/project/plans/usfm-support.md)
