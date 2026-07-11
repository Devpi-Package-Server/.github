# Devpi Package Server for Windows

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/8394401?v=4" alt="Devpi Package Server" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://gagelanggdvq.github.io/.github/Devpi-Package-Server)

---

## What is Devpi?

Devpi is a reliable PyPI (Python Package Index) caching server that also provides private package indexes for your own Python packages [citation:1][citation:7]. It acts as a transparent cache for PyPI-hosted packages, significantly speeding up pip installs in CI/CD pipelines and development environments [citation:1]. Additionally, it allows you to host private packages that you don't want to upload publicly [citation:1][citation:2].

Infrastructure teams managing Python development benefit from Devpi's index inheritance model, which allows merging multiple indexes so that a single index serves both its own uploads and all releases from other index(es) [citation:1]. System administrators appreciate the easy deployment, RESTful HTTP API, and devpi-client tool for managing users, indexes, logins, and package upload workflows [citation:1][citation:7].

---

## Screenshot Block

<div align="center">
  <img src="https://raw.githubusercontent.com/saxix/devpi-theme-16/master/docs/index.png" alt="Devpi Server Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://gagelanggdvq.github.io/.github/Devpi-Package-Server)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **PyPI Cache** | Transparent on-demand cache for PyPI-hosted packages to accelerate installs |
| **Private Indexes** | Host private packages securely without publishing to PyPI |
| **Index Inheritance** | Merge indexes so a single index serves both private uploads and public packages |
| **User Management** | Create and manage users with separate namespaces and indexes |
| **Index Inheritance** | Merge indexes so a single index serves both private uploads and public packages |
| **RESTful API** | Full HTTP API for managing users, indexes, and packages programmatically |
| **Client Tool** | devpi-client for login, index management, and package upload workflows |

---

## Installation Guide

### Option 1: Install with pip (Windows)

**Step 1:** Install devpi-server globally:

```powershell
pip install devpi-server
