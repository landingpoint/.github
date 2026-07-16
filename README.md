# .github

Organization-wide defaults for **LandingPoint**. Files here apply to every repo that doesn't define
its own. This repo is public **only** because GitHub requires the org `.github` repo to be public for
default community-health files to apply org-wide; it contains no sensitive content.

## Pull-request templates
Three archetype PR templates live in `.github/PULL_REQUEST_TEMPLATE/`. Because GitHub can't auto-pick by
repo type, select one with the `template` query parameter when opening a PR:

- Backend (FastAPI):  `...&template=backend.md`
- Frontend (TS/React): `...&template=frontend.md`
- Platform (Terraform): `...&template=platform.md`

Example: `https://github.com/landingpoint/<repo>/compare/dev...my-branch?template=backend.md`
A generic default (`.github/PULL_REQUEST_TEMPLATE.md`) is used when no template is specified.
