# starter-repo

A minimal starter repository scaffold for GitHub user `bbqpete65`.

## What's included

- `LICENSE` — MIT license
- `.gitignore` — common ignores (Node, Python, VS Code)
- `src/hello.py` — small example script

## Quick start

1. Initialize the repo locally and commit:

```bash
git init
git add .
git commit -m "Initial scaffold"
```

2. Create the GitHub repo and push (replace `starter-repo` and `bbqpete65`):

```bash
gh repo create bbqpete65/starter-repo --public --source=. --remote=origin --push
```

Or manually create a repo on GitHub and then:

```bash
git remote add origin https://github.com/bbqpete65/starter-repo.git
git branch -M main
git push -u origin main
```

## Run the example

```bash
python -m src.hello
```

Customize README, LICENSE and code before publishing.
