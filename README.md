# Markdown Utils

A Python package providing useful Markdown extensions for bloggers and writers.

## Features

- **Footnote Extension**: Add footnote support to your Markdown documents
- **Task List Extension**: GitHub-style task lists in Markdown
- Easy to use with standard Markdown processors

## Installation

```bash
pip install markdown-utils
```

## Usage

### Footnote Extension

```python
import markdown
from markdown_utils.extensions.footnote import FootnoteExtension

text = """
This is some text with a footnote.[^1]

[^1]: This is the footnote content.
"""

html = markdown.markdown(text, extensions=[FootnoteExtension()])
```

### Task List Extension

```python
import markdown
from markdown_utils.extensions.tasklist import TaskListExtension

text = """
- [x] Completed task
- [ ] Incomplete task
"""

html = markdown.markdown(text, extensions=[TaskListExtension()])
```

## Development

To install in development mode:

```bash
pip install -e .
```

## License

MIT
