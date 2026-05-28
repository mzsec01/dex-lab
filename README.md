# Kubernetes OIDC Authentication with GitHub + Dex

## Overview

This project demonstrates Kubernetes authentication using:

- GitHub Organization (identity source)
- Dex (OIDC provider / identity broker)
- Kubernetes API (OIDC authentication)
- Kubernetes RBAC (authorization)

### Architecture

```text
GitHub Org
    ↓
Dex
    ↓
Kubernetes API
    ↓
RBAC