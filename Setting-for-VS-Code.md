
## Hide files on File Explorer

- Open user setting: Ctrl+P > settings.json

```json
    "files.exclude": {
        "[Ii]con?": true,
        "**/.DS_Store*": true,
        "**/._*": true,
        "**/.[Tt]rashes": true,
        "**/[Tt]umbs.db": true,
        "**/.[Ss]potlight-V100": true,
        "**/ehthumbs.db": true,
        "**/__pycache__": true,
        "**/.github": true,
    },
```

## Exclude from search

```json
   "search.exclude": {
        "**/.git": true,
        "**/.svn": true,
        "**/bower_components": true,
        "**/html": true,
        "**/html/**": true,
        "**/node_modules": true,
        "**/tmp": true,
        "**/trlibrary": true,
        "**/setup": true,
        "**/__pycache__": true,
        "**/*.po": true,
        "**/*.pot": true,
    },
```