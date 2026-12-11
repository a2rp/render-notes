# Chapter 008: Docker Services and Container Deployments

Docker packages an application and its runtime environment into an image. Render can build a service from a repository's Dockerfile or deploy a prebuilt image from a container registry. A container does not remove the need to understand ports, storage, secrets, health, and process behavior.

## Learning goals

- understand image, container, registry, and Dockerfile;
- choose between a native runtime and Docker;
- build and run a small image locally;
- configure the service's command, port, and environment;
- know what to check when an image cannot build or pull.

## 1. The basic vocabulary

- **Dockerfile:** instructions used to construct an image.
- **Image:** packaged filesystem and metadata for running an application.
- **Container:** a running process created from an image.
- **Registry:** a place to store and distribute images, public or private.
- **Tag:** a human-readable image label such as `1.2.0`; a tag can be moved to another image.
- **Digest:** a content-derived identifier for a particular image version.

Render can build from a Dockerfile in your repository or pull an existing image from a supported registry. Image-backed services depend on the registry image remaining available for deploys, restarts, and scaling.

## 2. When to use Docker

Use a native Render runtime when the language is supported and the app only needs ordinary dependency installation and start commands. Docker can be useful when:

- the project already has a Dockerfile used consistently in development/production;
- it needs OS packages or a custom system environment;
- you want the same image artifact promoted between environments;
- the language/runtime is not supported as a native option.

Docker adds image build, size, registry, and security responsibilities. Do not use it solely because the word “container” sounds more production-ready.

## 3. A simple Node Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
CMD ["npm", "start"]
```

This illustrative Dockerfile assumes `npm start` launches a server from the project root. Adapt Node version, package manager, build steps, and output path to your application. For a TypeScript app, compile the code during build and copy/run the built output. Use a `.dockerignore` to exclude local dependencies, secrets, Git history, and temporary files.

Your server still needs to listen on Render's configured `PORT` and `0.0.0.0`. The Docker image does not automatically change application network behavior.

## 4. Build and run locally

```bash
docker build -t render-demo:local .
docker run --rm -e PORT=10000 -p 10000:10000 render-demo:local
```

Open `http://localhost:10000`. `-p` maps your computer's port to the container's port. Inside the application, listen on the `PORT` environment value; do not confuse container port with local host port.

Check the logs and exit code. If the process exits immediately, inspect `CMD`, dependencies, and the application's startup behavior.

## 5. Deploy from a Dockerfile

When creating a Render service from a repo, select Docker as the runtime and specify the Dockerfile path if it is not at the repository root. Render builds an image from the Dockerfile for deploys. You generally do not provide a separate native runtime build command because the Dockerfile defines the build steps.

Render uses the Dockerfile's `CMD` by default. A custom Docker command can override it, but prefer one source of truth unless a service-specific reason requires the override.

## 6. Deploy a prebuilt image

Build and push the image to a registry, then select an existing image for a Render service. Private images require registry credentials. Use a stable, unique tag or digest for releases. The `latest` tag is easy to move, which can make it unclear which exact artifact was deployed.

Render documents a `linux/amd64` image requirement for prebuilt images and an image-size limit; confirm current requirements in the deploy-image docs before publishing. Private registry credentials should be scoped to read-only image access when possible.

Unlike Git-backed services, an image-backed service may not automatically redeploy when a registry tag changes. Follow the current Render deploy method for a new image.

## 7. Storage and secrets inside a container

Container filesystems are not automatically durable across deploys or instance replacements. Use a managed database or object storage for durable data. If a persistent disk is attached, review its service-type, scaling, and deploy limitations.

Do not bake secrets into the image using `ENV`, `ARG`, or a copied `.env` file. Image layers can retain values even if a later layer deletes the file. Set runtime secrets through Render's environment configuration and avoid printing them.

## 8. Image security habits

- Use a maintained base image and update it regularly.
- Pin the runtime version deliberately.
- Exclude credentials and local junk with `.dockerignore`.
- Run only the processes and packages the app needs.
- Prefer a non-root user when the image/app supports it safely.
- Scan images with a suitable security tool in CI.
- Keep registry credentials out of source control.
- Preserve old versioned images long enough to support rollback.

## Exercises

### Exercise 1: Native or Docker?

An ordinary Express app uses only Node and npm packages. Which is usually the simpler first path?

**Answer:** The native Node runtime, unless the project needs custom system dependencies or already relies on Docker for consistency.

### Exercise 2: Port mapping

Why does a container need to listen on the same internal port that you map with `docker run -p`?

**Answer:** The host mapping forwards traffic to that container port. If the app listens somewhere else, the forwarded requests have no server to reach.

### Exercise 3: Secret in image

Why is copying `.env` into an image dangerous even if a later Dockerfile line deletes it?

**Answer:** Earlier image layers may still contain the file and its secret. Keep secrets out of the build context/image and inject them at runtime.

## Challenges

### Challenge A: Add a `.dockerignore`

Create ignore rules for a Node app.

**Sample answer:**

```text
node_modules
.git
.env
.env.*
coverage
dist
npm-debug.log*
```

Adjust rules if the Docker build requires a generated `dist` directory. Ignore files that contain secrets, but do not accidentally ignore required source.

### Challenge B: Make deployment reproducible

Describe how you would identify exactly which image was deployed and roll back.

**Answer:** Build a unique immutable release tag or record the image digest, deploy that exact reference, retain prior images, and use Render's current rollback/manual deployment controls to select a known-good image. Verify the old image remains pullable.

## Key takeaways

- Docker creates an image from a Dockerfile or distributes a prebuilt image through a registry.
- Native runtimes are usually simpler when they meet the app's needs.
- The application still must bind to the correct host/port and avoid assuming its filesystem is durable.
- Never bake secrets into a Docker image.
- Use traceable image versions and retain artifacts needed for rollback.

## Further reading

- [Render: Docker on Render](https://render.com/docs/docker)
- [Render: Deploy a Prebuilt Docker Image](https://render.com/docs/deploying-an-image)
- [Render: Web Services](https://render.com/docs/web-services)
- [Render: Deploys](https://render.com/docs/deploys)

**Next:** Chapter 009 explains deploy triggers, build steps, deploy history, and build caches.
