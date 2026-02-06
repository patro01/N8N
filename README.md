# N8N Local Development Setup

Docker-based N8N installation for building AI agents.

## Architecture
- **Docker Container**: Isolated N8N instance
- **Volume Mount**: Persistent storage in `n8n_data/`
- **Lazydocker**: Visual container management

## Quick Start

### Prerequisites
- Docker installed on WSL
- Lazydocker (optional)

### Installation
```bash
# Start N8N
docker compose up -d

# Access at http://localhost:5678
```

### Management
```bash
# View logs
docker logs -f n8n

# Monitor with lazydocker
lazydocker

# Stop
docker compose down

# Restart
docker compose restart
```

## File Structure
```
.
├── docker-compose.yml    # Configuration
├── n8n_data/            # Persistent data (gitignored)
│   ├── database.sqlite  # Workflows & credentials
│   └── .n8n/           # Settings
└── README.md
```

## Backup Your Work
```bash
# Backup workflows
tar -czf n8n-backup-$(date +%Y%m%d).tar.gz n8n_data/

# Restore
tar -xzf n8n-backup-YYYYMMDD.tar.gz
```

## Troubleshooting

### Container won't start
```bash
docker compose logs n8n
```

### Reset everything
```bash
docker compose down
rm -rf n8n_data/
docker compose up -d
```

### Port already in use
Change the port in docker-compose.yml:
```yaml
ports:
  - "5679:5678"  # Use 5679 instead
```

## Next Steps
- Import workflow JSON files into `/n8n_data/`
- Set up API credentials in N8N UI
- Create backup routine
