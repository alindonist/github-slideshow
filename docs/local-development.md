# Local development

This repository builds a Reveal.js slideshow with Jekyll. The provided scripts
install Ruby dependencies, run a local preview, and perform the same basic
site check used by the project.

## Prerequisites

Install Git, Ruby, and Bundler. The project scripts are POSIX shell scripts;
on Windows, run them from a Bash-compatible shell such as Git Bash or WSL.

## Set up and preview

```sh
git clone https://github.com/alindonist/github-slideshow.git
cd github-slideshow
./script/setup
./script/server
```

Jekyll normally serves the site at <http://127.0.0.1:4000>. Keep the server
running while you edit slides, layouts, or `_config.yml`, then refresh the
browser to review the result.

## Validate a change

Run the local build check before committing:

```sh
./script/cibuild
```

This command builds the site with a relative base URL and runs `htmlproofer`
against the generated `_site/index.html` file.

## Important notes

- Add presentation content in `_posts/`; shared markup lives in `_layouts/`
  and `_includes/`.
- Do not commit the generated `_site/` directory, Bundler cache, or other
  local build artifacts.
- Do not run `script/stage` for normal development. It is an internal staging
  helper that initializes a temporary repository and force-pushes the built
  site to a training environment.
