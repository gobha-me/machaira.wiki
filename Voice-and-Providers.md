# Voice and Providers

Sword talks to the model providers you choose, local or cloud. You choose them in **Settings**, and keys stay on the server.

This page covers voice, the study partner, semantic search and the module catalog. To run the services, see [Self-Hosting](Self-Hosting).

## Voice input and read-aloud

Select **Listen** on the Read screen to hear the current chapter through an explicit ordered list of browser, local, and cloud providers. Playback begins at the selected verse when there is one, highlights each verse when **Settings → Listening → Follow along** is enabled, and marks an enabled reading-plan chapter complete only after natural playback completion. The Listen bar names the active backend and reports visible fallback when a provider fails.

Configure the order under **Settings → Listening**. Browser speech remains an opportunistic option, not the definition of read-aloud support. Local and cloud requests go through the Sword server so API keys never reach the browser. Cloud TTS is disabled until it is explicitly placed in the saved order; only then may verse text be sent to that provider.

Two non-browser paths are supported:

- **Local OpenAI-compatible:** use a service exposing `POST /v1/audio/speech`. The tested CPU-first runtime is Kokoro-FastAPI v0.8.0 with base URL `http://127.0.0.1:8880/v1`, model `kokoro`, and voice `af_heart`. A local key is optional. **Test & load models** lists models when the runtime implements the OpenAI-compatible discovery endpoint; model and voice IDs remain manually editable.
- **Venice or another OpenAI-compatible cloud:** the Venice preset uses `https://api.venice.ai/api/v1`, model `tts-kokoro`, and voice `af_sky`. A cloud key is required, encrypted at rest, and used only by the server. Venice discovery filters to TTS models and loads the searchable voice catalog for the selected model. Voice fields accept case-insensitive name or ID searches; providers without a voice catalog remain usable through manual voice-ID entry.

Remote audio uses the per-account **Remote audio buffer** setting, which accepts 3–8 verses and defaults to 4.

Playback waits for that many remaining verses to be ready, reports preparation progress, and then maintains a bounded rolling window with at most two synthesis requests in flight per read-aloud session. The immediately previous verse remains reusable while spare capacity is biased forward; previous/next controls can seek within the chapter without regenerating retained audio. Rejected background work is removed so the foreground verse can retry before visible configured fallback.

Stop, pause/resume, replay, seeking, navigation cancellation, provider failure, and fallback apply to browser and generated audio. Browser-local WASM/WebGPU voices are not supported yet.

Search and the Study partner use a separate ordered voice-input graph configured under **Settings → Voice input**. Hold the microphone button with a pointer, or hold Space/Enter while it is focused, then release to transcribe. The control names the active browser, local, or cloud tier, reports fallback, and lets Escape or another press cancel. The transcript is appended to the draft but is never submitted automatically.

- **Browser recognition** remains an opportunistic fast path. Depending on the browser, its vendor may process microphone audio remotely.
- **Local OpenAI-compatible STT** sends a recording through the Sword server to a private endpoint exposing `POST /v1/audio/transcriptions`. The tested CPU-first runtime is Speaches 0.8.3 with `Systran/faster-whisper-small`, base URL `http://127.0.0.1:8000/v1`, and no required key. Use **Test & load models** to verify reachability and select a listed model without leaving Settings.
- **Cloud STT** supports Venice and other OpenAI-compatible transcription APIs. The Venice preset uses `https://api.venice.ai/api/v1` and `nvidia/parakeet-tdt-0.6b-v3`. Cloud audio is sent only after the user confirms and saves a provider order containing Cloud STT; keys remain encrypted and server-side.

The remote path requires `getUserMedia`, `MediaRecorder`, and a secure browser context. Current Chrome/Chromium, Firefox, and Safari can record a provider-supported WebM, Ogg, MP4, or WAV format; the server verifies the real duration and converts it to mono 16-kHz WAV.

Recordings are limited to 60 seconds and 8 MiB, live only in browser memory and a private temporary server directory with mode-0600 files, and are deleted immediately after the provider request. They are never stored in SQLite or logged. This path supplies reliable Linux/KDE voice input even when `SpeechRecognition` is absent.

## Kokoro CPU sizing and benchmark

Bundled Kokoro can take longer to generate a verse than to play it. The following is **one production sample, possibly cold**, supplied for issue #118 on **2026-10-22**, not a repeated benchmark or a steady-state latency claim:

- **Runtime:** `ghcr.io/remsky/kokoro-fastapi-cpu:v0.8.0`
- **CPU request / limit:** 500m / 2 CPU
- **Memory limit:** 4 GiB
- **Request:** `POST /v1/audio/speech`, Genesis 1:1 KJV (~56 characters), model `kokoro`, voice `af_heart`, `response_format: mp3`
- **Result:** HTTP 200, `audio/mpeg`, 49,964 bytes
- **Wall time:** 14.8 s

The reported audio length was approximately 3 s, implying an **estimated** realtime factor (RTF) of `14.8 / 3 ≈ 4.9`. Its exact duration was not measured.

RTF is request wall time divided by generated audio duration; below 1 means faster than realtime. CPU model, contention, throttling, thread settings and warm-up state were not recorded, so this sample cannot establish CPU scaling. No additional Kokoro measurements were possible in the issue workspace because Docker was absent.

For latency-sensitive CPU deployments, start evaluation with **at least four available CPU cores for TTS**, and reserve additional capacity for Sword and other inference services. This is an unmeasured sizing recommendation; validate it on the target hardware. The chart retains its small-cluster defaults of 500m/1 GiB requested and 2 CPU/4 GiB limited. To reserve four cores in an evaluation values file, use:

```yaml
inference:
  tts:
    mode: bundled
    resources:
      requests:
        cpu: "4"
        memory: 1Gi
      limits:
        cpu: "4"
        memory: 4Gi
```

These are `inference.tts.resources` settings; legacy `tts.sidecar.resources` applies only when using the deprecated `tts.sidecar.enabled` alias without `inference.tts.mode=bundled`. A larger request requires enough schedulable node capacity. A larger limit alone does not reserve CPU.

For an NVIDIA-equipped linux/amd64 node with the container runtime and device plugin configured, an alternative is `inference.tts.mode=bundled` plus `inference.tts.gpu.enabled=true`: the chart selects `ghcr.io/remsky/kokoro-fastapi-gpu:v0.8.0` and adds a limit of one `nvidia.com/gpu` by default (`inference.tts.gpu.resourceName` / `count`). GPU latency has not been measured here.

These examples are opt-in operator guidance; they change no active resource defaults or production configuration.

To reproduce the CPU comparison, use an isolated, nonproduction host with at least eight available cores. Install Node 22, `curl` and `ffprobe` (from FFmpeg). For each CPU limit **1, 2, 4, 8**, start a fresh instance of the same pinned image, keeping memory at 4 GiB, the host and thread settings fixed, and other inference traffic stopped. For example, for the two-core configuration:

```sh
docker run --rm -d --name kokoro-benchmark --cpus=2 --memory=4g \
  -p 127.0.0.1:8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:v0.8.0
curl --fail --max-time 10 http://127.0.0.1:8880/health
# Wait for health to succeed before running; loading models can take several minutes.
node scripts/benchmark-tts.mjs http://127.0.0.1:8880/v1 31 120 > kokoro-cpu-2.tsv
docker stop kokoro-benchmark
```

Repeat with `--cpus=1`, `4`, and `8` and matching output filenames; restart between runs.

The script accepts a base URL (including `/v1`; a root URL automatically gets `/v1`), a request count `N` (1–10000, default 10), and a per-request timeout in seconds (1–3600, default 120). It sends **N sequential requests**, cycling Genesis 1:1, Psalm 23:1 and John 11:35 from the KJV, using `kokoro` / `af_heart` / MP3. It contacts the provider directly, excluding Sword's buffering and concurrent requests. No authentication headers are sent; use a private, keyless evaluation endpoint.

Each TSV row includes the request number, curl's total latency in seconds (through full download), `ffprobe` audio duration, RTF, response bytes and the exact input text. Keep request 1 as the potentially cold sample; there is no hidden warm-up.

Compare warm samples by identical sentence (requests 4/7/10, for example, repeat Genesis 1:1), recording median and p95 across repetitions separately from request 1. Repeat fresh-instance runs to check cold-start variability.

Record the date, host CPU/architecture, available cores, request/limit settings, image digest, thread settings, and any throttling alongside results. HTTP/transport failures, non-MP3 content or invalid audio stop the run with a nonzero exit code; partial TSV output is not a complete benchmark.

The only recorded result remains the single two-core sample above; **1/4/8-core and GPU results are pending operator measurement**. Do not infer them from the sizing recommendation. The script's protocol and error-path tests run locally without Kokoro or Docker (FFmpeg tools required):

```sh
node --test scripts/benchmark-tts.test.mjs
```

## Study partner providers

Open **Settings → Study partner** after signing in and choose one of:

- **OpenAI-compatible** for OpenAI or another service exposing `/v1/chat/completions`.
- **Anthropic** for the Claude Messages API.
- **Local** for a keyless or authenticated OpenAI-compatible Llama-class server such as Ollama.

Enter the provider's base URL (ending at `/v1`, not the final operation path), then select **Test & load** to search the models visible to the supplied account. A discovered ID can be selected without leaving Settings, and the field continues to accept an exact manual ID.

Local URLs are resolved by the Sword server: `127.0.0.1` means the Sword container or pod itself, so containerized deployments generally need a reachable service DNS name or host gateway instead.

Chat responses stream through Sword; provider keys never return to the browser. Conversations and passage context are stored per account, remain selected while moving between screens, and can be reopened, renamed, or deleted from the Study partner history menu.

Use the **Study partner** button on any screen or **Ctrl/⌘+Shift+Y** to toggle the drawer. It sits beside desktop content and becomes a full-screen dialog on mobile.

Escape closes it while focus is inside; closing returns focus to the invoking control. Its open/closed preference syncs with your account. The context chip follows the current chapter, selected verses, or selected Scripture text; drafts and streamed replies survive closing the drawer or switching screens.

Assistant replies render safe Markdown while user questions remain plain text. Raw HTML and remote images are disabled, unsafe link protocols are rejected, and external web links open in a separate tab without opener access. Each assistant reply can be copied as its original Markdown source.

Recognized Scripture references in ordinary response text open the passage in the current Study translation without clearing the active conversation; code and existing links are left unchanged.

## Provider model discovery

Discovery is always explicit: changing a URL never sends a request. **Test & load** uses a staged URL/key without saving an incomplete configuration, while a matching saved provider can reuse its encrypted key. **Refresh** bypasses the five-minute in-memory success cache. Keys are sent only by the Sword server and are never included in a discovery response.

- OpenAI-compatible endpoints use `GET /models`. The standard response reports identifiers and owners but not task capabilities, so those entries are labeled **Compatibility not reported** rather than guessed from model names.
- Anthropic uses its paginated Models API and reports display names and token limits.
- A Local chat or embedding endpoint first checks Ollama's richer `/api/tags` installed-model list, then falls back to OpenAI-compatible discovery for vLLM and other servers.
- Venice cloud STT/TTS requests are filtered to `asr` or `tts`; selecting a Venice TTS model loads its compatible voices. Other OpenAI-compatible audio services keep manual voice entry available.

An unavailable, unauthorized, unsupported, timed-out, oversized, or malformed discovery response is reported inline and never prevents manual configuration. Existing/manual IDs remain in the field when a refresh omits them and receive an unavailable warning. Discovery follows no redirects, reads at most 2 MiB and 500 models across at most ten pages, and times out after ten seconds.

## Semantic search

Open **Settings → Semantic search** and configure either an OpenAI-compatible embeddings API or a local endpoint such as Ollama. The embedding provider is separate from the study-partner chat provider, so Anthropic chat can be paired with any embeddings service. Enter the provider base URL ending at `/v1`, use **Test & load** or enter an embedding model ID manually, save it, then select **Build index**.

Building sends text from eligible installed Scripture and Generic Book modules to the provider in bounded batches; external services may charge for that usage.

Modules identified by their repository as public domain are eligible automatically. Every other license stays off until that user reviews it and explicitly opts in from Library details. The UI reports real indexed chunk and module counts.

Installing or removing a corpus, changing its opt-in, or changing the endpoint/model marks the index stale until the next successful rebuild. Exact note and journal search remains local and does not send personal writing to the embeddings provider.

The embedding provider setting defaults to 32 verses per rebuild request and accepts values from 1 to 64. OpenAI-compatible cloud services commonly accept the default; LiteLLM/vLLM deployments, Ollama, and small local or sidecar runtimes may need a lower value depending on their configured limits and available memory.

If a provider explicitly rejects a batch as too large, Sword retries that batch at the reported limit (or progressively halves it) and uses the smaller size for the rest of the rebuild. Other 400/413/422 responses are reported without retrying so configuration or model errors cannot loop indefinitely. Semantic-search queries remain single-input requests.

## Catalog coverage and local imports

The Library combines Biblical Texts, Generic Books, lexicons, and commentaries from every repository in the official SWORD master repository list. Repository health is visible after each forced refresh; when one source is unavailable, its cached catalog remains usable and is labelled. Module IDs include the repository, so duplicate names never install from an arbitrary source.

Canon coverage is evidence-based. Installed Bibles are inspected live. Selected English Deuterocanon/Apocrypha editions have a checked-in audit keyed to the exact repository, module name, and version; a different version is shown as “not yet audited.” The collection includes official public-domain Enoch and Jubilees Generic Book modules when offered, but does not claim to provide a complete English Ethiopian Orthodox 81-book canon. Kindle, EPUB, and PDF files are not imported.

The 2026-08-24 audit found no standalone, complete modern-English Apocrypha in the official catalog. The broadest current public-domain English options—including WEB British Edition 2025 and the 2012 LXX editions—bundle their additional books with a Bible and expose their exact keyed coverage in Library details.

Administrators can import a standard SWORD ZIP from Library. Imports are limited to one 8 MiB ZIP and 64 MiB expanded data, reject traversal paths, absolute paths, backslashes, symlinks, unsupported drivers, missing data, and collisions, and publish module configuration only after validation. Run `npm run audit:catalog` to reproduce the live candidate audit in an isolated temporary SWORD home; it writes `catalog-audit-output.json` for maintainer review and leaves the active library untouched.

---

[Back to Home](Home) · [Sword on GitHub](https://github.com/gobha-me/machaira)

<!-- Agent: Arete -->

<!-- Verified live after PR #451 merge (Agent: Mira) -->
