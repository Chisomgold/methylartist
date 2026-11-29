# Methylartist Documentation Update – Agent Instructions

## 1. Repository setup
- Fetch all remotes.
- Inspect local and remote branches.
- Switch to the `docs-update` branch.
- Bring it up to date with `main`. Document the `methylartist` script on `main`.
- Find the last commit on `docs-update` (`git log -1`).
- Inspect the files that commit added or changed.
- Read the existing `.rst` files in `docs/`. Treat them as the template for structure and detail.

## 2. Understand the current CLI
- Read the main `methylartist` Python script in the repository root.
- Pay attention to the `argparse` configuration and main block.
- Identify:
  - All available subcommands.
  - Current arguments and options for each subcommand.
  - Required and optional parameters.
  - Default values and expected input formats.
  - Help descriptions and relevant command behaviour.
- Use the current script as the authoritative source for CLI documentation. Existing documentation may contain outdated commands and options.

## 3. Documentation goals
- Update the existing documentation rather than starting from scratch.
- Preserve the useful structure and content of the existing `.rst` files.
- Bring all command examples, arguments, options and explanations in line with the current CLI implementation.
- Make the documentation functional, accurate and easy to navigate.
- Avoid inventing functionality or documenting options that no longer exist.

## 4. Documentation appearance
- Keep the documentation roughly in the style of the [Pysam documentation](https://pysam.readthedocs.io/en/latest/api.html).
- Keep it clean and professional.
- Check new content against the existing theme and `docs/_static/custom.css`.
- Keep these style elements:
  - Shaded code blocks.
  - Clear separation between the sidebar, headings and content.
  - Distinct sections and subsections.
  - Structured command options and examples.
  - Subtle colour accents.

**Technical constraints:**
- Use the existing Sphinx and ReadTheDocs setup.
- Prefer small adjustments to the existing theme and CSS.
- Only change configuration or dependencies where necessary to achieve the desired appearance.
- Avoid introducing an entirely new documentation framework or unnecessary dependencies.

## 5. Working approach
- Inspect before modifying.
- Keep changes focused on documentation and its presentation.
- Verify that RST syntax and Sphinx references are valid.
- Where possible, build the documentation locally to catch errors.
- Do not modify the main Python script or change CLI functionality.
- Flag ambiguities or discrepancies between existing documentation and the actual implementation rather than guessing.
- Add CLAUDE.md file to gitignore; if it's on main branch, move it to current branch
