# GitHub Actions: build and push a Docker image

A small FastAPI app used to practise a CI pipeline with GitHub Actions.

## What happens on every push

The workflow in `.github/workflows/DockerBuild.yml`:

1. Checks out the code
2. Logs in to Docker Hub using the `DOCKERTOKEN` repository secret
3. Builds the image `mayankthakur656/fastapi-app:v0.1`
4. Pushes it to Docker Hub

## Run it locally

```bash
docker build -t fastapi-app .
docker run -p 8080:80 fastapi-app
```

Then open <http://localhost:8080>.

## Endpoints

| Path | Returns |
| --- | --- |
| `/` | Author details |
| `/{data}` | A greeting that echoes `data` |

Screenshots of the exercise are in `screenshots/`.
