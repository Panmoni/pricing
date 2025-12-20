# Quadlet Deployment Files

This directory contains Podman Quadlet configuration files for deploying the pricing server as systemd services.

## Files

- `pricing.pod` - Pod definition with shared network namespace and port mappings
- `redis.container` - Redis cache service configuration
- `pricing-server.container` - Pricing server application configuration

## Installation

1. Copy these files to `~/.config/containers/systemd/`:
   ```bash
   cp deploy/*.{pod,container} ~/.config/containers/systemd/
   ```

2. **Important**: Update the `.env` file path in `pricing-server.container` to match your repository location:
   ```ini
   Volume=/path/to/your/repo/pricing/.env:/app/.env:ro
   ```

3. Reload systemd and start the services:
   ```bash
   systemctl --user daemon-reload
   systemctl --user start redis.service
   systemctl --user start pricing-server.service
   ```

4. Enable services to start on boot (optional):
   ```bash
   systemctl --user enable redis.service pricing-server.service
   ```

## Verification

Check that services are running:
```bash
systemctl --user status pricing-server.service
systemctl --user status redis.service
podman ps
```

