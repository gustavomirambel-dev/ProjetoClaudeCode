# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## GitHub Repository

Remote: https://github.com/gustavomirambel-dev/ProjetoClaudeCode

## Auto-push on commit

A `post-commit` hook is configured at `.git/hooks/post-commit` that automatically runs `git push origin main` after every commit. This means every `git commit` will instantly sync changes to GitHub — no manual push needed.

## Development workflow

1. Make changes to files
2. Stage changes: `git add <file>` or `git add .`
3. Commit: `git commit -m "description"`
4. Push to GitHub happens automatically
