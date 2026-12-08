
---

## Assessment CI - Vote Docker Image Smoke Test

### Purpose

This GitHub Actions workflow verifies that the Vote application Docker image builds successfully, starts correctly, and serves its root page.

### What the workflow checks

1. Checks out the proposed pull request code.
2. Builds the existing `./vote/Dockerfile` using `./vote` as the build context.
3. Starts a container from the built image.
4. Maps host port 8080 to container port 80.
5. Sends an HTTP GET request to `/`.
6. Retries for up to approximately 60 seconds, requiring HTTP 200.
7. Captures container logs on failure and removes the test container.

### How to rerun

Open a pull request or push another commit to the pull request branch to trigger the workflow.

To manually test locally from the repository root:

```bash
docker build -t vote-smoke-test:ci -f ./vote/Dockerfile ./vote

docker run -d --name vote-smoke-test -p 8080:80 vote-smoke-test:ci

curl -i http://localhost:8080/

docker logs vote-smoke-test

docker rm -f vote-smoke-test
```

### Limitation

The smoke test only verifies that the Vote application starts and serves its root page with HTTP 200. It does not test vote submission, Redis connectivity, or the complete application stack.

### Assessment details

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Workflow implementation commit: `c29fd30`
- Runner: GitHub-hosted `ubuntu-24.04`
- Git version (local): `2.52.0.windows.1`
- Docker version: Record the version from the GitHub Actions logs.
- Smoke test result: HTTP 200 - Passed
