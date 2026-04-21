# Grafana Docker Setup

## Overview
Automated Grafana Docker Image Build with CI/CD

## Run

```bash
docker run -d -p 3000:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  zurgigas/grafana-docker:1.0
```

## Access
http://localhost:3000

Login:
- admin / admin

## DockerHub
https://hub.docker.com/r/zurgigas/grafana-dockers
