# Self-Hosting

Run Sword on your own machine, server or cluster. The app, the UI and its screens are called **Sword**. The repo, image and chart are called `machaira`.

![Sword deployment options. Every install needs a stable MACHAIRA_SECRET_KEY and a persistent data volume at /app/server/data. Then pick one way to run it: from source with npm run dev, Docker Compose, the container image ghcr.io/gobha-me/machaira, or the Helm chart at deploy/helm/machaira. Optional, drawn dashed: private CPU inference for embeddings (Ollama), speech-to-text (Speaches) and text-to-speech (Kokoro), off by default.](https://raw.githubusercontent.com/gobha-me/machaira/main/docs/images/deployment.svg)

Every install needs two things. A stable `MACHAIRA_SECRET_KEY`, and a persistent data volume at `/app/server/data`.

Pick one way to run it:

- [Docker Compose](#docker-compose) for one host.
- [Container image](#container-image) for plain `docker run`.
- [Kubernetes with Helm](#kubernetes-with-helm) for a cluster.
- [Local development](#local-development) to run from source.

Settings, providers and voice are covered in [Voice and Providers](Voice-and-Providers).

## Docker Compose

Compose 2.24 or newer is the supported single-host deployment. Copy the safe template, generate a stable encryption key, and start the lightweight application-only profile:

```sh
cp .env.example .env
sed -i "s|^MACHAIRA_SECRET_KEY=.*|MACHAIRA_SECRET_KEY=$(openssl rand -base64 32)|" .env
docker compose up -d
```

Open **http://localhost:5274**. The application binds to loopback by default; set `MACHAIRA_BIND_ADDRESS=0.0.0.0` only when a firewall and TLS-terminating reverse proxy protect the host. Only the application port is published. Inference containers stay on the private Compose network.

Optional profiles use the same pinned CPU-first providers and defaults as Helm:

- **Embeddings only:** `COMPOSE_PROFILES=embeddings docker compose up -d`
- **Speech-to-text only:** `COMPOSE_PROFILES=stt docker compose up -d`
- **Text-to-speech only:** `COMPOSE_PROFILES=tts docker compose up -d`
- **Both voice directions:** `COMPOSE_PROFILES=voice docker compose up -d`
- **Complete easy mode:** `COMPOSE_PROFILES=easy docker compose up -d`

Use `COMPOSE_PROFILES` rather than the `--profile` flag: the value selects both the services and the matching non-secret provider descriptors loaded by Sword. Set it in `.env` to make a profile persistent. Bundled providers then appear in Settings with readiness and prefilled private URLs; users still explicitly save and enable them.

### Image version tip

The image tag comes from `MACHAIRA_VERSION`. Set it in `.env` to the release you want to run.

On `main` at commit `8a72132` (Dec 10, 2026), `.env.example` lists `0.18.0` and `compose.yaml` falls back to `0.19.2` if the variable is unset. The latest release is on the [Releases page](https://github.com/gobha-me/machaira/releases).

### Provider matrix

Compose and Helm share this tested provider matrix. Each entry shows the runtime, the tested default, the cache, and Helm's request and limit.

- **Embeddings**
  - Runtime: Ollama 0.32.15 (CPU)
  - Default: `all-minilm:22m`, batch 16
  - Cache: `embedding-model-cache`
  - Request and limit: 500m / 512 MiB and 2 CPU / 2 GiB
- **Speech-to-text (STT)**
  - Runtime: Speaches 0.8.3 CPU
  - Default: `Systran/faster-whisper-small`, CPU int8
  - Cache: `stt-model-cache`
  - Request and limit: 1 CPU / 2 GiB and 2 CPU / 4 GiB
- **Text-to-speech (TTS)**
  - Runtime: Kokoro-FastAPI v0.8.0 CPU
  - Default: `kokoro`, voice `af_heart`
  - Cache: the model is baked into the image
  - Request and limit: 500m / 1 GiB and 2 CPU / 4 GiB

The request and limit are Helm's pair. Compose applies the upper bound as its service limit. Model-loader helpers are separately capped and exit after readiness is established.

For TTS latency evidence, CPU sizing recommendations and the reproducible CPU-limit comparison, see [Kokoro CPU sizing and benchmark](Voice-and-Providers#kokoro-cpu-sizing-and-benchmark).

The complete CPU stack needs roughly four cores and 8 GiB of memory for practical startup headroom.

The CPU images support linux/amd64 and linux/arm64.

Initial Ollama and Speaches model downloads can take several minutes; named volumes preserve those caches and application data across `docker compose down` and recreation.

Never use `docker compose down --volumes` unless all application data and cached models may be deleted.

For an NVIDIA-equipped linux/amd64 host with the NVIDIA Container Toolkit installed, select the CUDA images and reserve one GPU per inference service with the override:

```sh
COMPOSE_PROFILES=easy docker compose -f compose.yaml -f deploy/compose/gpu.yaml up -d
```

Every bundled service can instead be omitted and configured as a Local or cloud provider in each user's Settings.

To advertise a private externally managed endpoint to every user, leave profiles disabled and set the non-secret `MACHAIRA_DEPLOYMENT_PROVIDERS_JSON` descriptor in `.env`; the template includes an embeddings example. `host.docker.internal` resolves to the Compose host on Linux and Docker Desktop.

Provider credentials remain encrypted per-user Settings data and must not be placed in `.env` descriptors.

## Container image

The root Dockerfile builds the native SWORD binding, server, and client in a multi-stage Node 22 image. The runtime image contains the native runtime libraries but not the compiler toolchain.

```sh
docker build -t machaira:local .
docker volume create machaira-data
export MACHAIRA_SECRET_KEY="$(openssl rand -base64 32)"
docker run --name machaira --rm \
  -p 5274:5274 \
  -e MACHAIRA_SECRET_KEY \
  -v machaira-data:/app/server/data \
  machaira:local
```

Open **http://localhost:5274**. Reuse the same secret and volume on every restart. Released images are published as `ghcr.io/gobha-me/machaira:<version>` for `linux/amd64` and `linux/arm64`.

## Kubernetes with Helm

The chart deploys exactly one application replica because SQLite and the native SWORD engine are single-writer resources. It creates a `ReadWriteOnce` claim for both the database and installed modules, and expects the encryption key in an existing Secret.

The chart can also add a private CPU-first inference stack to the same Pod. Each capability is disabled by default and uses the same `disabled`, `bundled`, or `external` mode vocabulary:

```sh
helm upgrade --install machaira deploy/helm/machaira \
  --namespace machaira \
  --set inference.embeddings.mode=bundled \
  --set inference.stt.mode=bundled \
  --set inference.tts.mode=bundled
```

Bundled providers appear in Settings with live readiness and prefilled internal URLs. Selecting a provider only fills the editable configuration: users must still save it, explicitly put Local TTS or STT in an ordered voice graph, and explicitly start a semantic-index build.

The deployment never silently enables cloud processing. Inference ports are not added to the Service or Ingress.

The shared provider matrix is documented in the [Docker Compose](#docker-compose) section above. The complete Helm CPU profile requests roughly 2.1 CPU and 3.75 GiB of memory including Sword; a 4-core, 8-GiB node leaves practical startup and filesystem headroom.

These startup figures do not guarantee realtime TTS; see [Kokoro CPU sizing and benchmark](Voice-and-Providers#kokoro-cpu-sizing-and-benchmark) for resource overrides.

Initial Ollama and Speaches downloads persist in PVC cache subpaths. Set a capability's `persistence.enabled=false` for an intentionally ephemeral cache.

For a private, keyless OpenAI-compatible service managed outside the chart, use `external` mode; the chart registers the supplied endpoint but deploys no sidecar:

```sh
helm upgrade --install machaira deploy/helm/machaira \
  --namespace machaira \
  --set inference.embeddings.mode=external \
  --set inference.embeddings.external.baseUrl=http://embeddings.inference.svc.cluster.local/v1 \
  --set inference.embeddings.model=my-embedding-model
```

Provider credentials and cloud providers remain per-user Settings data encrypted by Sword; do not put them in chart values.

NVIDIA GPU overrides set `inference.<capability>.gpu.enabled=true`, add the configured `nvidia.com/gpu` limit, and select the pinned CUDA image (the documented GPU profile is linux/amd64). Adjust resource limits for the installed GPU and model.

The legacy `tts.sidecar.*` and `stt.sidecar.*` values remain accepted as deprecated aliases.

```sh
kubectl create namespace machaira
kubectl create secret generic machaira \
  --namespace machaira \
  --from-literal=MACHAIRA_SECRET_KEY="$(openssl rand -base64 32)"

helm upgrade --install machaira ./deploy/helm/machaira \
  --namespace machaira \
  --set ingress.host=bible.example.com
```

The defaults expect an `nginx` IngressClass and cert-manager `letsencrypt-prod` ClusterIssuer. Override `ingress.className`, `ingress.annotations`, `ingress.tls`, and `persistence.storageClass` in a values file for the target cluster. Set `image.pullSecrets` if the registry requires credentials, or set `image.repository` and `image.tag` to use a locally published image.

For a consistent manual backup, scale the Deployment to zero and snapshot or copy the PVC. Keep the Kubernetes Secret with the backup: losing `MACHAIRA_SECRET_KEY` makes encrypted provider credentials unrecoverable.

Restore the Secret and PVC together before scaling back to one.

The chart marks its PVC to survive `helm uninstall`; delete that claim explicitly only when its data is no longer needed.

## Local development

### Requirements

- **Node.js 20+** and npm.
- **A C/C++ toolchain**, because `node-sword-interface` compiles `libsword` on install. On Debian/Ubuntu:

  ```sh
  sudo apt-get install build-essential cmake ffmpeg pkg-config subversion \
    libcurl4-openssl-dev libicu-dev zlib1g-dev
  ```

  (`subversion` is required by the build; a missing `svn` shows up as a CMake `Subversion_WC_INFO` failure. `ffmpeg`/`ffprobe` validate and normalize microphone recordings before transcription.)

### Getting started

```sh
npm install            # installs both workspaces; compiles libsword (first run is slow)
export MACHAIRA_SECRET_KEY="$(openssl rand -base64 32)"
npm run dev            # runs server (:5274) and client (:5273) together
```

Then open **http://localhost:5273**.

On a new database, the login screen asks you to create the first administrator. Public sign-up is then closed; that administrator can provision or disable additional accounts from Settings. Keep `MACHAIRA_SECRET_KEY` stable across restarts — losing it makes encrypted provider credentials unrecoverable.

To run the halves separately:

```sh
npm run dev:server     # Fastify on :5274  (honours PORT if set)
npm run dev:client     # Vite on :5273, proxies /api -> :5274
```

**First run:** nothing is installed yet, so Read/Study/Search show an empty state. Open **Library**, install a translation (e.g. *KJV*), and it becomes available everywhere. Install *StrongsGreek* / *StrongsHebrew* to enable lexicon lookups, and a module with embedded tags (e.g. *KJVA*) to see Strong's glosses in Study.

## Storage and data

- **SWORD modules** are downloaded to `server/data/sword/` (gitignored) — the "everything on your machine" install root.
- **Accounts, sessions, encrypted secrets, notes, and highlights** live in `server/data/machaira.sqlite` by default and are isolated by account. Stop the server before copying the SQLite file for a simple consistent backup.
- **Reader position, reading-plan progress, and settings** remain browser-local. Reader position is isolated by account in each browser and does not sync across browsers or devices. Settings offers a one-time, non-destructive import when legacy IndexedDB notes or highlights are found, and exports current server-backed personal data as Markdown + JSON.

## Server configuration

Set these as environment variables.

- `HOST`: default `127.0.0.1`. Fastify listen address. The container sets `0.0.0.0`.
- `PORT`: default `5274`. Fastify listen port.
- `MACHAIRA_DB_PATH`: default `server/data/machaira.sqlite`. SQLite database path.
- `MACHAIRA_SECRET_KEY`: required. Base64-encoded 32-byte encryption key. Generate it with `openssl rand -base64 32`.
- `MACHAIRA_ORIGIN`: default same-origin only. Exact browser origin allowed for cross-origin API requests.
- `MACHAIRA_DEPLOYMENT_PROVIDERS_JSON`: default unset. Non-secret deployment-provider descriptors generated by Helm or Compose, or supplied for private external endpoints. Invalid values fail server startup.
- `NODE_ENV`: default development. Set to `production` to mark the session cookie `Secure`.
- `MACHAIRA_HSTS`: default `true` in production, otherwise `false`. Enables HSTS (one year, no subdomains) and CSP HTTPS upgrades. Set `false` for HTTP-only hosting. Set `true` only behind TLS, including TLS terminated by Traefik. Only `true` and `false` are accepted.

### Security headers

Fastify applies security headers to static files, APIs, streams, and errors. The CSP restricts scripts and API/SSE connections to the same origin, forbids inline scripts and `eval`, and permits `blob:` media for read-aloud playback.

Fonts are self-hosted under `/fonts` with their OFL files, and the CSP names no third-party font host.

Inline styles remain allowed for Vue's dynamic style bindings (reader highlights, progress bars, font sizes, and theme variables); the Vite build precompiles templates and extracts component styles, so scripts need no equivalent exception.

Framing is denied by both `frame-ancestors` and `X-Frame-Options`.

---

[Back to Home](Home) · [Sword on GitHub](https://github.com/gobha-me/machaira)

<!-- Agent: Arete -->

<!-- Verified live after PR #451 merge (Agent: Mira) -->
