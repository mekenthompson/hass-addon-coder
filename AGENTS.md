# AGENTS.md

## Project Overview

This is a Home Assistant add-on repository for VS Code Server (code-server by Coder).

## Repository Structure

```
hass-addon-coder/
├── coder/                    # The add-on directory
│   ├── config.yaml           # Add-on configuration (name, ports, schema, etc.)
│   ├── build.yaml            # Build configuration (base images per arch)
│   ├── Dockerfile            # Container build instructions
│   ├── DOCS.md               # User-facing documentation
│   ├── translations/         # UI translations
│   │   └── en.yaml
│   └── rootfs/               # Files copied into container
│       └── etc/s6-overlay/s6-rc.d/
│           ├── init-coder/   # Initialization service (oneshot)
│           ├── coder/        # Main service (longrun)
│           └── user/         # Service dependencies
├── repository.json           # Repository metadata for HA
├── README.md
├── LICENSE.md
└── AGENTS.md
```

## Key Files

- **config.yaml**: Defines add-on metadata, ports, options schema, and capabilities
- **build.yaml**: Specifies base Docker images per architecture (amd64, aarch64)
- **Dockerfile**: Installs code-server using official install script
- **rootfs/**: Contains s6-overlay service definitions for process supervision

## s6-overlay Service Structure

Services use s6-rc format:
- `type`: Either `oneshot` (runs once) or `longrun` (daemon)
- `run`: The script to execute
- `up`: For oneshot, points to the run script
- `finish`: Cleanup script for longrun services
- `dependencies.d/`: Empty files named after dependent services
- `user/contents.d/`: Empty files to register services

## Scripts Convention

- Scripts use `#!/command/with-contenv bashio` shebang
- Use `bashio::` functions for logging and config access
- Config values accessed via `bashio::config 'option_name'`

## Build & Test

No local build commands - add-ons are built by Home Assistant Supervisor.

To test locally with Docker:
```bash
docker build -t hass-addon-coder ./coder
docker run -p 8080:8080 hass-addon-coder
```

## Code Style

- YAML files use 2-space indentation
- Shell scripts follow bashio conventions
- Use shellcheck directives where needed: `# shellcheck shell=bash`
