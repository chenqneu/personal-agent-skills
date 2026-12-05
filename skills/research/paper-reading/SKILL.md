---
name: paper-reading
description: Read and analyze research papers using structured,
  source-grounded analysis with standardized output requirements.
---

# Paper Reading

## Inputs

- First argument: paper source (PDF, URL, DOI, arXiv ID, etc.).
- Second argument (optional): output Markdown file path.
- Optional: user goal and additional requirements.

## Workflow

1. Read and follow `third_party/paper-reading-card/SKILL.md`,
   relative to this skill's directory.
2. Apply the output requirements below.

## Output

- Use Simplified Chinese for all user-facing interactions
  and the reading card, preserving key English technical terms.
- Save the reading card as a Markdown (.md) file.
- Use the user-specified output path if provided.
- Otherwise, save to the current working directory (`./`),
  using the source filename stem if available;
  otherwise, use the paper title.
  Append a timestamp in `YYYYMMDD_HHMMSS` format.
- Ensure the output filename ends with `.md`.
- Create the output directory if it does not exist.
- Use a temporary directory for intermediate files and clean
  it up after successful completion.
