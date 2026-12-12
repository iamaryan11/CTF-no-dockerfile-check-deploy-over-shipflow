# CTF-no-dockerfile-check-deploy-over-shipflow

Test application repository without a user-authored `Dockerfile`, used to validate end-to-end deployments on **Shipflow**.

## Purpose

This repository verifies the zero-config build and deployment path when a project does not include a custom `Dockerfile`:

1. **Validation & Cloning:** Repository URL is checked and cloned into a temporary build workspace using `simple-git`.
2. **Encrypted Environment Config:** Project environment variables are encrypted at rest with AES-256-GCM and decrypted for build and runtime execution.
3. **Job Scheduling:** Deployment jobs are queued and processed via BullMQ.
4. **Zero-Config Build (Railpack):** Because no `Dockerfile` is present, Railpack inspects the repository and builds an OCI image via Docker Buildx.
5. **Container Execution:** Dockerode creates and starts the container on the internal network with configured environment variables and port bindings.
6. **Reverse Proxy & TLS:** Caddy registers the subdomain route and provisions HTTPS certificates so the deployed app is reachable externally.
