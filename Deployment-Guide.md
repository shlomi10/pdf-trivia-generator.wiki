# 🚀 Deployment Guide

## Docker Deployment

Use the prebuilt image from Docker Hub:

```bash
docker pull shlomi10/pdf-trivia-app:<tag>
docker-compose up -d
```

Use a script to pull latest increment:
```bash
# Find latest tag (e.g. 16)
curl https://hub.docker.com/v2/repositories/shlomi10/pdf-trivia-app/tags | jq '.results[].name'
```

---

## CI/CD

The project uses GitHub Actions:

- Build & test on push
- Docker image built and pushed to Docker Hub
- Deployed via `docker-compose`

See `.github/workflows/dockerhub-push.yml`