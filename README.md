# th_claw_core

Self-owned replica of the GitHubClaw Core package. Contains the pre-built Cloudflare Worker, Terraform configurations, and D1 database migrations for the GitHubClaw (龍蝦堡) platform.

## Structure

```
th_claw_core/
├── GitHubClawCore/
│   ├── index.js              # Cloudflare Worker (bundled)
│   └── migrations/           # D1 database migrations
│       ├── 0001_create_schedules.sql
│       ├── 0002_create_kv_state.sql
│       ├── 0003_create_issue_metadata.sql
│       ├── 0004_create_workflow_notifications.sql
│       └── 0005_create_album_queue.sql
├── Terraform/
│   ├── main.tf               # Cloudflare resources
│   ├── variables.tf          # Input variables
│   ├── outputs.tf            # Output values
│   └── versions.tf           # Provider requirements
└── .github/workflows/
    └── publish-package.yml   # Builds and publishes the package to GitHub Pages
```

## Package Distribution

The package is distributed as a zip file via GitHub Pages:

- **Package**: `https://thenghui.github.io/th_claw_core/github-claw-worker-package.zip`
- **Manifest**: `https://thenghui.github.io/th_claw_core/github-claw-worker-package.json`

## Usage

This package is consumed by the deploy workflow in your GitHubClaw instance repo (e.g., `th_claw_demo`). The deploy workflow downloads the package, extracts the Terraform configs and Worker code, and applies them to your Cloudflare account.

## License

This project is based on the GitHubClaw platform by [duotify](https://github.com/duotify).
