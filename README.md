# FiatMatch Developer Documentation

Official API documentation and integration guides for FiatMatch merchants, partners, and third-party developers.

## Repository layout

- `docs.json` configures the Mintlify site and navigation.
- `api-reference/` contains the partner-facing endpoint pages.
- `openapi/fiatmatch-api.yaml` contains the OpenAPI 3.0 specification for the merchant API.
- `authentication.mdx`, `sandbox.mdx`, and `errors.mdx` explain key setup and integration basics.
- `API_ENDPOINT_INVENTORY.md` lists the merchant-facing secret-key routes.
- `API_AUTHENTICATION_AUDIT.md` documents merchant secret-key authentication and the sandbox/live base URLs.

## Run locally

Requires Node.js 20.17 or later. Install the Mintlify CLI and start the local preview from the repository root, where `docs.json` lives:

```bash
npm install -g mint
mint dev
```

Open `http://localhost:3000` to review the site.

## Validate

Run Mintlify's build, navigation, and link checks before opening a pull request:

```bash
mint validate
mint broken-links
```

The OpenAPI specification is at `openapi/fiatmatch-api.yaml`. Mintlify reads it from the API Reference navigation and generates interactive endpoint pages.

## Contribute

1. Create a feature branch from `main`.
2. Edit the relevant MDX page or OpenAPI operation. Keep examples aligned with the schema and use `x-api-key` for merchant authentication.
3. Run `mint validate` and `mint broken-links`.
4. Open a pull request and review the rendered preview before merging.

## Deployment

Mintlify connects to this GitHub repository through its GitHub App. Configure the repository and production branch in Mintlify Git Settings. Because `docs.json` is at the repository root, no subdirectory setting is needed. A merge to the configured production branch triggers a deployment; pull request previews depend on the Mintlify plan and GitHub App permissions.
