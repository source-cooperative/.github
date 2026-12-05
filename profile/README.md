# Source Cooperative

Source Cooperative is a neutral, non-profit data-sharing utility. It lets people publish, discover, and access datasets over standard HTTP and S3-compatible APIs, whether the data is hosted by Source or in a storage account its owner controls.

This page describes how the pieces fit together. Setup and development instructions live in each repository's own README.

## Where to start

- **Browse and manage data products:** [source.coop](https://source.coop)
- **Understand the system:** [docs.source.coop](https://docs.source.coop)
- **Access data via S3 API:** [data.source.coop](https://data.source.coop), or the [CLI](https://cli.source.coop)
- **Build against the API:** [api.docs.source.coop](https://api.docs.source.coop)
- **Check service health:** [status.source.coop](https://status.source.coop)

## The system at a glance

```mermaid
flowchart LR
    browser(["Browser<br/>people"])
    tools(["Tools<br/>CLI · GDAL · DuckDB"])

    app["<b>source.coop</b><br/>UI + metadata API<br/>on Vercel"]
    proxy["<b>data.source.coop</b><br/>S3-like object storage API<br/>on Cloudflare"]

    ddb[("DynamoDB<br/>metadata tables")]
    storage[("Object storage<br/>AWS S3 · Azure · …")]

    browser -->|HTTPS| app
    tools -->|S3 API| proxy
    app -->|reads / writes| ddb
    proxy -->|reads / writes| storage
    proxy -.->|reads product metadata| app
    app -.->|reads / writes objects| proxy
```

## Platform

| Service | Repo | Purpose |
|---|---|---|
| [source.coop](https://source.coop) | [source.coop](https://github.com/source-cooperative/source.coop) | The web application and API. Users browse, create, and manage accounts, organizations, and data products. |
| [data.source.coop](https://data.source.coop) | [data.source.coop](https://github.com/source-cooperative/data.source.coop) | The data proxy: serves reads and writes against the underlying storage, authorizing each request against Source Cooperative's metadata. Built on [developmentseed/multistore](https://github.com/developmentseed/multistore), a set of components for building an S3 API gateway. |

## Docs and operations

| Site | Repo | Purpose |
|---|---|---|
| [docs.source.coop](https://docs.source.coop) | [docs.source.coop](https://github.com/source-cooperative/docs.source.coop) | User and developer docs, plus the developer blog. |
| [api.docs.source.coop](https://api.docs.source.coop) | [api.docs.source.coop](https://github.com/source-cooperative/api.docs.source.coop) | Reference documentation for the Source Cooperative API. |
| [ui.source.coop](https://ui.source.coop) | [source.coop](https://github.com/source-cooperative/source.coop) | Storybook documenting the web application's UI components. |
| [status.source.coop](https://status.source.coop) | [status.source.coop](https://github.com/source-cooperative/status.source.coop) | Uptime monitoring and public status page ([Upptime](https://upptime.js.org)). |

## Tooling

- **[cli.source.coop](https://cli.source.coop)** ([source-coop-cli](https://github.com/source-cooperative/source-coop-cli)): command-line client. Handles browser-based login (OIDC) and exchanges it for temporary S3 credentials (via AWS STS), so standard S3 tools can talk to Source.
- **[homebrew-tap](https://github.com/source-cooperative/homebrew-tap)**: Homebrew formulae for installing Source Cooperative tools, such as the CLI (`brew tap source-cooperative/tap`).

## Viewers

Small web apps that preview a remote file directly in the browser, without downloading it. Some can be embedded as an iframe.

| Viewer | File type | Repo |
|---|---|---|
| [zarr-viewer](https://source-cooperative.github.io/zarr-viewer/) | Zarr | [zarr-viewer](https://github.com/source-cooperative/zarr-viewer) |
| [cog-viewer](https://source-cooperative.github.io/cog-viewer/) | Cloud Optimized GeoTIFF (COG) | [cog-viewer](https://github.com/source-cooperative/cog-viewer) |
| [parquet-table](https://source-cooperative.github.io/parquet-table/) | Parquet | [parquet-table](https://github.com/source-cooperative/parquet-table) |
| [csv-table](https://source-cooperative.github.io/csv-table/) | CSV | [csv-table](https://github.com/source-cooperative/csv-table) |
| [json-viewer](https://source-cooperative.github.io/json-viewer/) | JSON (with an OpenEO tab) | [json-viewer](https://github.com/source-cooperative/json-viewer) |
| [image-viewer](https://source-cooperative.github.io/image-viewer/) | Images | [image-viewer](https://github.com/source-cooperative/image-viewer) |
| [model-viewer](https://source-cooperative.github.io/model-viewer/) | 3D models | [model-viewer](https://github.com/source-cooperative/model-viewer) |
| [pdf-viewer](https://source-cooperative.github.io/pdf-viewer/) | PDF | [pdf-viewer](https://github.com/source-cooperative/pdf-viewer) |
| [zip-viewer](https://source-cooperative.github.io/zip-viewer/) | ZIP contents | [zip-viewer](https://github.com/source-cooperative/zip-viewer) |

## Infrastructure

| Concern | Provider | Notes |
|---|---|---|
| Authentication | [Ory](https://www.ory.sh) | Identity, login, and sessions for the web application. |
| API and frontend | Vercel | Hosts `source.coop` (the web application, its API, and the Storybook at `ui.source.coop`). |
| Data proxy | Cloudflare | Runs `data.source.coop` at the edge. |

## Contributing

Open an issue or pull request on the relevant repo. Governance documents are in [governance](https://github.com/source-cooperative/governance).
