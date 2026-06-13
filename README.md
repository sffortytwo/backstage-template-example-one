# Backstage Template Example

A simple Backstage Software Template for learning purposes.

## Repository Structure

```
.
├── catalog-info.yaml   # The Template entity — this is what you import into Backstage
├── template.yaml       # Duplicate of catalog-info.yaml (alternative import target)
└── skeleton/           # Files rendered when the template runs
    ├── catalog-info.yaml   # Component entity created for each generated service
    ├── README.md           # README for the generated service
    └── index.js            # Placeholder source file
```

## How to Import This Template into Backstage

### Option 1: Register via the UI

1. Open your Backstage instance and go to **Catalog → Register Existing Component**
2. Paste the URL to the raw `catalog-info.yaml` in this repo, e.g.:
   ```
   https://github.com/YOUR_ORG/YOUR_REPO/blob/main/catalog-info.yaml
   ```
3. Click **Analyze** → **Import**

The template will appear under **Create → Choose a template**.

### Option 2: Add to `app-config.yaml`

To have it load automatically on startup, add it to your Backstage config:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/YOUR_ORG/YOUR_REPO/blob/main/catalog-info.yaml
      rules:
        - allow: [Template]
```

Then restart Backstage.

## How the Template Works

When a user runs this template in Backstage:

1. **Parameters** — Backstage shows a form. The user fills in `name`, `description`, `owner`, and a target Git repo.
2. **fetch:template** — The `skeleton/` directory is copied and all `${{ values.* }}` placeholders are replaced with the user's input.
3. **publish:github** — The rendered files are pushed to a new Git repository.
4. **catalog:register** — The new repo's `catalog-info.yaml` is registered in the Backstage catalog as a `Component`.

## Customizing the Template

- Add more fields to `parameters` in `catalog-info.yaml` to collect more user input.
- Add files to `skeleton/` to include them in every generated service.
- Swap `publish:github` for `publish:gitlab` if you use GitLab.
- Browse available actions at `https://YOUR_BACKSTAGE/create/actions`.
