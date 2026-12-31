**English** | [Русский](README_RU.md)

# `packwiz-git` — a utility integrating with [packwiz](https://github.com/packwiz/packwiz) projects

A lightweight utility for updating `index.toml` and `pack.toml` directly from files added to the `git` staging area, eliminating line-ending (CRLF/LF) headaches by using a single source of truth.

With a `pre-commit` hook (optional):
```bash
packwiz-git refresh && git add index.toml pack.toml
```

Simply run:
```bash
git add .
git commit
```

to save a valid modpack version in every commit you create!

---

## Features

**packwiz-git refresh**
Generate and update `packwiz` hashes exclusively and directly from files staged in `git`.
Any changes not ready to be saved in a commit will be ignored by this command when generating `index.toml` and `pack.toml`.

---

## Configuration

---

## Installation

```bash
npm install -g packwiz-git
```

---

## Usage

If you installed the package globally:
```bash
packwiz-git refresh
```

Or run without installation:
```bash
npx packwiz-git refresh
```

---

## Building from Source

Run the following commands:

```bash
npm install
npm run build
npm link
```

After that, the `packwiz-git` command will be available in your terminal.
