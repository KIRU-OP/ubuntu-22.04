# Ubuntu 22.04

A small, reusable Ubuntu 22.04 (Jammy) development container.

## Included

- Ubuntu 22.04 base image
- Python 3, pip, venv and development headers
- Node.js 22 and npm
- Git, curl, wget, build tools and common Linux utilities
- Bash, Nano, Vim, tmux and screen

## Build and start

Requires Docker Engine and the Docker Compose plugin.

```bash
docker compose up -d --build
```

Open a shell:

```bash
docker exec -it ubuntu-22-04 bash
```

Check versions:

```bash
cat /etc/os-release
python3 --version
node --version
npm --version
git --version
```

Your project files placed in the local `workspace/` directory are mounted at `/workspace` in the container.

## Important

This repository defines a Docker image. A Git-based app importer that only clones source files (for example, a py4web app importer) will not build or replace its host/container operating system from this Dockerfile. The platform must explicitly support Dockerfile builds and container execution for this environment to run.

The container is isolated from the host OS. It does not convert the host machine to Ubuntu.
