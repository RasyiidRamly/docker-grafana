# Grafana Docker Setup

## Overview
This project runs Grafana using Docker.

## Run

```bash
docker run -d -p 3000:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  rasyiid/grafana-docker:1.0
```

## Access
http://localhost:3000

Login:
- admin / admin

## DockerHub
https://hub.docker.com/r/zurgigas/grafana-dockers
