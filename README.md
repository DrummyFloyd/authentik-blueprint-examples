# Authentik Blueprint Examples

An opinionated collection of [Authentik](https://goauthentik.io) blueprints for managing applications, providers, flows, and other configuration as code.

## Overview

This repository contains pre-configured Authentik blueprints organized for deployment via Kustomize. The blueprints are split into two main categories:

- **Core Configuration**: Authentication flows, groups, users, notifications, and outposts
- **Application Providers**: SSO/OAuth/SAML configurations for various applications

## Structure

```
.
├── flows/                  # Authentication flows
│   ├── authentication.yaml
│   ├── default-passwordless.yaml
│   ├── authentifcation-ldap.yaml
│   └── recovery.yaml
├── apps/                   # Application providers
│   ├── argocd.yaml
│   ├── grafana.yaml
│   ├── nextcloud.yaml
│   ├── paperless-ngx.yaml
│   ├── prometheus.yaml
│   ├── alertmanager.yaml
│   ├── longhorn.yaml
│   ├── romm.yaml
│   ├── sparkyfitness.yaml
│   └── media/              # Media stack apps
│       ├── jellyfin.yaml
│       ├── jelyseerr.yaml
│       ├── joal.yaml
│       ├── prowlarr.yaml
│       ├── qbittorrent.yaml
│       ├── radarr.yaml
│       └── sonarr.yaml
├── common_groups.yaml      # Reusable group definitions
├── users.yaml              # User configurations
├── brands.yaml             # Branding settings
├── notifications.yaml      # Notification rules
├── outposts.yaml          # Outpost configurations
└── kustomization.yaml     # Kustomize configuration
```

## Usage

This repository uses Kustomize to generate ConfigMaps for Authentik blueprint deployment.

### Deploy all blueprints

```bash
kubectl apply -k .
```

### Generate ConfigMaps locally

```bash
kustomize build .
```

The kustomization generates two ConfigMaps:

- `ak-blueprints`: Core Authentik configuration (flows, groups, users, notifications, outposts, brands)
- `ak-apps`: Application provider configurations

## Customization

1. Fork or clone this repository
2. Modify existing blueprints or add new ones
3. Update `kustomization.yaml` to include your custom blueprints
4. Deploy using Kustomize

## Blueprint Format

All blueprints follow the [Authentik Blueprint Schema](https://goauthentik.io/blueprints/schema.json) and are designed to be idempotent and declarative.

## License

Feel free to use and modify these blueprints for your own Authentik deployment.
