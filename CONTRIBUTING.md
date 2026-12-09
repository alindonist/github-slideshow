# Contributing

Thanks for helping improve this GitHub Learning Lab slideshow. The site is
built with Jekyll and Reveal.js, so changes to slides, layouts, and site
configuration can be previewed locally before they are shared.

## Before you start

- Use a separate branch for each focused change, such as
  `docs/update-local-guide`.
- Keep changes small and avoid unrelated formatting changes.
- Do not commit passwords, tokens, private URLs, or other sensitive data.

## Local workflow

1. Clone the repository and create a branch.
2. Install the project dependencies with `./script/setup`.
3. Preview the slideshow with `./script/server`.
4. Run `./script/cibuild` before opening a pull request. It builds the Jekyll
   site and checks the generated `index.html` for broken links and other HTML
   problems.

See [the local development guide](docs/local-development.md) for the complete
setup and command reference.

## Where to make changes

- Add or update slides in `_posts/`.
- Adjust reusable page structure in `_layouts/` and `_includes/`.
- Update presentation settings in `_config.yml`.
- Keep generated output, dependency caches, and local editor files out of
  commits.

## Style and review

- Follow the repository's `.editorconfig` settings. Markdown uses four-space
  indentation for nested content.
- Write clear, descriptive commit messages, for example
  `docs: clarify local preview steps`.
- Explain what changed and how you checked it in the pull request description.
- Include a screenshot or brief recording when a visual slide or layout change
  needs review.
