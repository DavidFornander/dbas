# Personal latex compiler

Personal workspace for LaTeX documents.

## Structure

- `public/` - Public materials and completed assignments
- `private/` - Private work, notes, and drafts (not tracked in git)

## LaTeX Setup

This workspace uses **Tectonic** - a lightweight, modern LaTeX engine.

### Why Tectonic?

- **Minimal installation** (~50MB vs 7GB for full MacTeX)
- **Auto-downloads packages** as needed
- **Fast compilation** with live PDF preview
- **Clean and modern** approach to LaTeX

### Installation

```bash
# Install Tectonic
brew install tectonic

# Install LaTeX Workshop extension for VS Code
code --install-extension james-yu.latex-workshop
```

### Usage

1. Open any `.tex` file in VS Code
2. Save the file (`Cmd+S`)
3. PDF auto-compiles and updates in real-time
4. View PDF with "View LaTeX PDF" button or side panel

The workspace is pre-configured to use Tectonic for all LaTeX compilation.
