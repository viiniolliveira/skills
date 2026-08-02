---
name: biome-setup
description: Use when installing Biome in a Bun JavaScript or TypeScript project, creating biome.json, adding lint/format scripts, or applying the user's standard Biome configuration.
---

# Biome Setup

Use this skill when the user asks to install, configure, or standardize Biome in a project.

## Goal

Install `@biomejs/biome` and apply the user's standard `biome.json` configuration.

## Workflow

1. Inspect the project package manager before installing.
2. If the project uses Bun, install Biome with:

```bash
bun add -d @biomejs/biome
```

3. Create or replace `biome.json` with the standard config below.
4. Add scripts to `package.json` if they are missing. The standard `check` script must format/fix `./src` with Biome before running TypeScript:

```json
{
  "scripts": {
    "check": "bunx biome check --write ./src && bunx tsc --noEmit",
    "lint": "biome lint .",
    "format": "biome check --write ."
  }
}
```

5. Run validation:

```bash
bun run check
```

6. If `bun run check` changes files, inspect the resulting diff and mention that Biome applied safe fixes/formatting under `./src`.

## Standard biome.json

Always use this exact configuration unless the user explicitly asks for changes:

```json
{
  "$schema": "https://biomejs.dev/schemas/2.5.1/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "ignoreUnknown": false
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "indentStyle": "space",
      "semicolons": "asNeeded"
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  }
}
```

## Notes

- `biome lint .` checks lint rules without forcing formatting changes.
- `biome check --write .` applies formatting, lint safe fixes, and organize imports.
- Biome 2.5 may warn that `rules.recommended` is deprecated in favor of `preset`. Keep the user's standard config unchanged unless they ask to migrate it.
- Do not run project-wide formatting automatically unless the user asks for formatting or accepts the resulting broad diff.
