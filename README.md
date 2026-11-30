<div align="center">

<img src="assets/icon.svg" alt="Face Blacklist Engine icon" width="120" />

# 🛡️ Face Blacklist Engine

### *Real-time biometric watchlist screening for banking*

> An end-to-end face recognition service that turns a photo into a 128-dimensional embedding
> and searches it against a watchlist in milliseconds. It runs on-premise, in an **air-gapped
> production environment** at a Turkish participation bank.

<br/>

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-YuNet_%2B_SFace-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-CUDA-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-DC244C?style=for-the-badge&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_26ai-AI_Vector_Search-F80000?style=for-the-badge&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-Air--gapped-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

> The source code and deployment details are private and covered by a confidentiality agreement
> with the client. This page documents the system, the architecture and the engineering decisions
> behind it.

---

## 🖥️ Preview

<div align="center">
<table>
  <tr>
    <td align="center" valign="top"><img src="screenshots/01_dashboard.png" width="440" alt="Operations dashboard" /><br/><sub><b>Operations dashboard</b><br/>Enroll, verify and the live screening panel</sub></td>
    <td align="center" valign="top"><img src="screenshots/02_match.png" width="440" alt="Watchlist match" /><br/><sub><b>Watchlist match</b><br/>A live selfie matched to the photo on an enrolled ID card<br/>(cosine similarity 0.643, threshold 0.41)</sub></td>
  </tr>
</table>

<sub>Personal data in the screenshots is redacted, and client branding is removed.</sub>
</div>

---

## 🎯 The Problem

Banks must stop people on a watchlist from opening accounts or making transactions, both at
the branch and in digital channels. Name and ID checks fail when someone uses forged or borrowed
documents. A face check closes that gap, but only under strict conditions:

- **It must be fast.** Screening is one step in a live customer flow, so it has to finish in milliseconds.
- **It must stay on-premise.** Biometric data is *special category personal data* under KVKK
  (the Turkish equivalent of GDPR). It cannot leave the bank, and the target servers have no
  internet access.
- **It must be explainable.** A false alarm stops a real customer and a miss lets a risk
  through, so the score has to be honest and the threshold has to be backed by measurements.
- **It must integrate cleanly.** Several internal teams consume it, so it needs a stable
  contract, traceable requests and predictable errors.

---

## 🌟 Key Features

- **⚡ Sub-40 ms screening:** about **38 ms** end-to-end per request on CPU for a typical face
  image (~34 ms detection + embedding, ~3 ms vector search)
- **👁️ Two-stage face pipeline:** OpenCV **YuNet** detection and landmarks, and **SFace**
  128-d embeddings. Both models are lightweight and **Apache-2.0** licensed.
- **🔌 Pluggable vector store:** **Qdrant** (HNSW) or **Oracle 26ai AI Vector Search**, chosen
  by one environment variable. Both stores were verified against live databases to give the same decisions.
- **🎮 GPU-ready with no silent fallback:** SFace runs on **ONNX Runtime + CUDA** when a GPU is
  present. If a GPU is required but missing, the container refuses to start instead of
  quietly running on CPU.
- **📏 Measurement, not decisions:** the API returns the raw cosine similarity, the threshold
  used and **face quality signals**. The consuming application decides what to do with them.
- **📖 Integration-first API:** Spring Boot gateway with a full **OpenAPI 3 / Swagger UI**
  contract, one shared error body with machine-readable `error_code`s, and end-to-end
  **`X-Request-Id`** tracing.
- **📦 Versioned model weights:** the ONNX weights ship as their **own OCI image** and are
  verified with SHA-256 before the AI service can start.
- **🔒 Hardened for production:** non-root containers, pinned images and dependencies, upload
  limits, timeouts, loopback-only internal ports and structured JSON logs.
- **🖥️ Operations dashboard:** web UI for enrolling, live verification, browsing records and deletion.

---

## 🏗️ Architecture

### Principles

1. **One way in.** The Spring Boot gateway is the only exposed port. The AI engine and the
   vector database listen on loopback only.
2. **The service measures, people decide.** No business rule lives in the engine. It returns
   `raw_score`, `threshold`, `matched_id` and quality signals. Callers can override the
   threshold per request.
3. **The storage layer is replaceable.** All vector access goes through one interface, so the
   bank's database strategy can change without touching the face pipeline.
4. **Models are artifacts, not code.** Weights are versioned and checksummed separately from
   the application image.
5. **Fail loud.** Corrupt images, missing faces, an unreachable GPU and storage errors each
   have their own error code. Nothing is silently swallowed.

### System overview

```mermaid
flowchart LR
  Client["Web dashboard<br/>and internal channels"]
  subgraph Pod["Podman pod (only :8080 exposed)"]
    GW["API gateway<br/>Java 17 · Spring Boot 3.2<br/>OpenAPI 3 · Swagger UI"]
    AI["AI engine<br/>Python 3.11 · FastAPI<br/>YuNet + SFace · ONNX Runtime"]
    VS[("Vector store<br/>Qdrant 1.18 (HNSW, cosine)<br/>or Oracle 26ai (VECTOR 128 FLOAT32)")]
    MI["model-init job<br/>SHA-256 check, atomic publish"]
    VOL[("model-weights volume<br/>mounted read-only")]
  end

  Client -- "multipart image + X-Request-Id" --> GW
  GW -- "REST, bounded timeouts" --> AI
  AI -- "128-d cosine top-k" --> VS
  MI --> VOL --> AI
```

| Layer | Responsibility | Stack |
|---|---|---|
| **Gateway** | Request validation, `X-Request-Id` handling, proxying, OpenAPI contract, static dashboard | Java 17, Spring Boot 3.2, springdoc-openapi, RestTemplate |
| **AI engine** | Decode, detect, align, embed, search, quality signals, error contract, JSON logging | Python 3.11, FastAPI, Uvicorn, OpenCV, ONNX Runtime, NumPy, Pydantic |
| **Vector store** | 128-d embeddings and record metadata, nearest-neighbour search | Qdrant 1.18 or Oracle 26ai AI Vector Search (`python-oracledb` thin mode) |
| **Model weights** | Versioned ONNX weights, integrity check, publishing to a shared volume | Separate OCI image + init job |

### Face pipeline

```mermaid
flowchart LR
  A["Decode upload<br/>to BGR"] --> B["Downscale large<br/>images"] --> C["YuNet: detect,<br/>pick best face"]
  C --> D["Crop with<br/>25% margin"] --> E["Standardize<br/>to 250×250"] --> F["YuNet again:<br/>precise landmarks"]
  F --> G["SFace alignCrop<br/>112×112"] --> H["128-d embedding,<br/>L2-normalized"]
```

The second detection pass on the clean, standardized crop gives more precise eye, nose and
mouth landmarks than detection on the full photo, and alignment quality drives embedding
quality. A regression script checks the pipeline against OpenCV's native reference output on
**950 images**. It must match bit-exactly (cosine **1.000000**).

### Pluggable vector store

```python
class BaseVectorStore(ABC):
    def ensure_store(self) -> None: ...                       # idempotent collection / table + index
    def upsert(self, point_id, vector, payload) -> None: ...
    def search(self, query_vector, limit=1) -> list[VectorRecord]: ...
    def retrieve(self, point_id): ...
    def delete(self, point_id) -> bool: ...

# VECTOR_STORE_TYPE=qdrant      -> QdrantVectorStore (HNSW, ef=128)
# VECTOR_STORE_TYPE=oracle26ai  -> OracleVectorStore (VECTOR(128, FLOAT32) + IVF vector index)
```

```sql
SELECT id, metadata, image_base64,
       1 - VECTOR_DISTANCE(embedding, :p_vec, COSINE) AS raw_score
FROM   face_blacklist
ORDER  BY VECTOR_DISTANCE(embedding, :p_vec, COSINE)
FETCH  FIRST :p_limit ROWS ONLY;
```

**Qdrant ↔ Oracle parity check** (same faces written to both stores, then queried):

| Check | Result |
|---|---|
| Cosine similarity difference | **< 0.00005** (equal to 4 decimal places) |
| Match decisions at the production threshold | **100% identical** |
| Query latency | Qdrant **1.7 – 4.7 ms** · Oracle 26ai **0.7 – 6.9 ms** |

### Deployment

The production servers have no internet access. Images are built for `linux/amd64`, exported as
OCI archives, transferred and loaded into a **rootful Podman pod** on RHEL. The model-init job
runs first and publishes verified weights into a named volume. The AI engine mounts that volume
read-only, and only the gateway port is published outside the pod. Every component has a
pinned version, and the previous images stay on the server, so a rollback means restarting with
the old tag.

---

## 📊 Threshold & Accuracy

The threshold was chosen with a sweep on the public **LFW** (Labeled Faces in the Wild) dataset:
**200 enrolled people** and **300 strangers** who are not on the list.

| Threshold | TP | FN | FP | TN | Recall | False alarm rate | Precision | F1 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0.35 | 193 | 7 | 28 | 272 | 96.5% | 9.3% | 87.3% | 0.917 |
| 0.38 | 190 | 10 | 8 | 292 | 95.0% | 2.7% | 96.0% | 0.955 |
| **0.41** | **189** | **11** | **1** | **299** | **94.5%** | **0.3%** | **99.5%** | **0.969** |
| 0.44 | 185 | 15 | 0 | 300 | 92.5% | 0.0% | 100% | 0.961 |

Enrolled people score **0.62** on average and strangers **0.29**, a clear margin. The API
contract states the limits openly: at 0.41, about 5 in 100 listed people are still missed, so
the check is documented as **one signal in a review flow, not a standalone blocking control**.

### Follow-up research: the threshold must grow with the gallery

A larger offline benchmark (**1,680 enrolled / 4,069 strangers**) showed that a threshold tuned
on a small gallery does not hold at scale. The 0.41 threshold gave a **6.8%** false alarm rate
at that gallery size. The same study compared alignment strategies and found that the
250×250 standardization step stretches non-square crops:

| Pipeline (large gallery) | Recall at ≤1% false alarms | Latency (small face, 1500×2000 photo) |
|---|:---:|:---:|
| Current: stretched 250×250 crop | 85.7% | ~194 ms |
| Square crop + re-detect | **92.4%** | – |
| Square crop + re-detect, detection at 640 px | **93.9%** | **~54 ms** |

These results drive the next release: a square-crop pipeline, a recalibrated threshold and a
migration job that re-embeds existing records from their stored images.

---

## 🔧 Engineering Deep Dives

Before the first production deployment I reviewed the system end to end and fixed every finding
with a measurement behind it. A few of them:

<details>
<summary><b>GPU acceleration that never ran</b></summary>
<br/>

The original GPU code called `setPreferableBackend()` on OpenCV's `FaceDetectorYN` and
`FaceRecognizerSF`. **Those classes don't have that method**, and the PyPI OpenCV wheels are
built without the CUDA DNN backend at all. A `try/except` swallowed the error, so on a GPU
server the system would have run 100% on CPU and nobody would have noticed.

**Fix:** SFace inference moved to **ONNX Runtime's CUDAExecutionProvider**. I reproduced
OpenCV's internal preprocessing exactly (RGB order, NCHW float32, no scaling). With `swapRB=False`
the cosine against the native output was 0.928; with the correct settings it is **1.000000**.
Because the embeddings are bit-exact, **existing records stayed valid with no re-enrollment**.
When a GPU is required, every failure path now raises and stops the container, and a cheap
`/dev/nvidia*` check runs first, so a missing driver fails in seconds instead of hanging at startup.
</details>

<details>
<summary><b>Event loop blocking, and the thread-safety bug behind the fix</b></summary>
<br/>

The first k6 load test (500 virtual users) missed its own `p95 < 400 ms` target by a wide
margin. The cause: endpoints were `async def` but ran CPU-bound inference inline, which
blocks the worker's event loop and serializes every request.

Switching to plain `def` lets FastAPI run requests in its threadpool, but that exposed a second
problem: the global detector's `setInputSize()` mutates shared state. Measured with 40 images on
8 threads:

| Detector | Wrong results | Exceptions |
|---|:---:|:---:|
| Shared global instance | 1 | **37** |
| Thread-local instances | **0** | **0** |

Both changes had to ship together. The threadpool size is bounded too, because every thread
holds its own model copy in memory.
</details>

<details>
<summary><b>Detection cost grows with the square of resolution</b></summary>
<br/>

| Detector input | Time |
|---|:---:|
| 320×320 | 9 ms |
| 640×640 | 31 ms |
| 1024×1024 | 78 ms |
| 2000×2000 | **475 ms** |

SFace itself takes ~7 ms, so the bottleneck is **detection, not embedding**. I added a separate
detection resolution: the detector runs on a downscaled copy and the bounding box is mapped
back to full resolution. On 60 images the mapping error was 0.2 px on average and 1.3 px at
most. The default was left unchanged until it could be validated with real production photos.
That validation became the 640 px result in the research above.
</details>

<details>
<summary><b>Model weights as a separate, verified artifact</b></summary>
<br/>

The old "model container" did nothing: the service read weights from a host folder, and since
there was no `.dockerignore`, they were also baked into the image. **565 MB** of datasets and
weights went into every build context.

Now the ONNX weights live in their own versioned OCI image. An init job verifies SHA-256
checksums, publishes atomically (`.tmp` + `mv`), skips files that are already up to date and
exits. The AI service starts only after the job succeeds (`service_completed_successfully`)
and mounts the volume read-only. Build context: **565 MB → ~50 KB**.
</details>

<details>
<summary><b>Multi-worker startup races and a storage downgrade panic</b></summary>
<br/>

- Several Uvicorn workers created the collection at the same time, and the losers crashed on
  HTTP 409. The conflict is now tolerated.
- "Container started" doesn't mean "database ready". A readiness retry loop replaced the crash loop.
- OpenCV defaulted to 20 threads per worker. Multiplied by the worker count, that oversubscribed
  the CPU, so thread counts are now divided across workers.
- Pinning Qdrant to an older version caused a storage panic: **Qdrant can't read data written by
  a newer version**. The pin was set to the version that wrote the data, and the rule went into
  the deployment guide.
</details>

### Security hardening

| Finding | Fix |
|---|---|
| "Delete the whole watchlist" endpoint had no protection | Requires an admin token; returns 404 when no token is configured |
| Vector database had no API key | API key is mandatory; the stack won't start without one |
| `allow_origins=*` combined with credentials | Origins and credentials are configured separately |
| Unlimited upload size on the AI port | 20 MB upload and 8 KB metadata limits |
| Containers ran as root | Non-root user (uid 10001) everywhere |
| `:latest` tags and unpinned Python deps | All images and dependencies pinned (an unpinned rebuild was pulling OpenCV 5.0) |
| Gateway HTTP client had no timeouts | 3 s connect / 30 s read, so a stuck AI engine can't exhaust Tomcat threads |
| Corrupt images reported as "no face" | Separate `INVALID_IMAGE` error |

---

## 📡 API

| Endpoint | Purpose |
|---|---|
| `POST /verify` | Search a face against the watchlist (`threshold`, `limit` 1–25, `include_matched_image`, `reject_multiple_faces`) |
| `POST /enroll` | Add a face with free-form JSON metadata (≤ 8 KB) that is returned on every match |
| `GET /image/{id}` | Fetch a stored image as base64 JSON when it isn't included in the match response |
| `DELETE /delete/{id}` | Remove a record |
| `GET /sample_faces` | Browse stored records |
| `GET /health` | Models, embedding size, execution providers, GPU status, default threshold |

```json
{
  "request_id": "branch-desk-12345",
  "is_blacklisted": true,
  "raw_score": 0.6159,
  "threshold": 0.41,
  "matched_id": "7c12afcd-926c-4549-a17a-da57aaf49c2b",
  "metadata": { "record_no": "WL-0001", "source": "demo" },
  "quality": { "faces_detected": 1, "detection_confidence": 0.9423, "face_size_px": 132 },
  "candidates": null,
  "total_time_sec": 0.038
}
```

- **`raw_score` is the single source of truth.** Earlier versions exposed a "confidence %"
  that showed every match above the threshold as ≥ 85%. I removed it because it hid the real similarity.
- **Quality signals are separate from similarity.** More than one face, low detection confidence
  or a face smaller than ~80 px tells the caller to ask for a better photo.
- **One error body for everything:** `{ request_id, error_code, message }`, with codes such as
  `NO_FACE_DETECTED`, `MULTIPLE_FACES`, `INVALID_IMAGE`, `IMAGE_TOO_LARGE`, `NOT_FOUND`,
  `STORAGE_ERROR` and `AI_UNAVAILABLE`. Clients branch on the code, never on the message text.
- **Traceability:** a caller's `X-Request-Id` is kept (or generated), returned in the body and
  headers, and written to both services' JSON logs, which can go straight into ELK or Splunk.

---

## 🔒 Privacy by Design

- Images sent to `/verify` are **never stored or logged**. Only enrolled records are kept.
- Debug crop output is off by default and documented as test-only, because it writes biometric data to disk.
- Internal ports are loopback-only, and the vector database requires an API key.
- The review delivered a KVKK checklist for the bank's governance teams: explicit consent flow,
  retention and destruction policy, encryption at rest, and access logging.

---

## 🧪 Testing & Quality

| Suite | What it proves |
|---|---|
| Vector store unit tests | Interface, both drivers and the factory, with mocks |
| Pipeline regression | Embeddings match OpenCV's native reference bit-exactly (950 images) |
| Qdrant integration | Upsert, search, retrieve and delete round trip |
| Oracle live E2E | Table, vector index, upsert, search and cleanup against a real database |
| Store parity E2E | Same faces in Qdrant and Oracle give the same scores and decisions |
| LFW benchmarks | Threshold sweeps and recall / false alarm curves |
| k6 + InfluxDB + Grafana | 500-VU staged load test with p95/p99 thresholds and a provisioned dashboard |

---

## 🚀 Timeline

| Date | Milestone |
|---|---|
| Jul 2026 | Prototype; moved from a TensorFlow / MTCNN stack to **OpenCV YuNet + SFace** (lighter, fully Apache-2.0) |
| Aug 2026 | LFW threshold sweep, operations dashboard, k6 + Grafana load-test stack, end-to-end architecture review |
| Sep 2026 | Production hardening, OpenAPI contract, **pluggable Qdrant / Oracle 26ai store**, test suite, **air-gapped deployment** |
| Oct 2026 | v3.2: stored images as base64 JSON, unified business error contract, Oracle CLOB binding fix |
| Nov 2026 | Large-gallery benchmark and square-crop pipeline research |

**Next:** square-crop pipeline with a recalibrated threshold and a re-embedding migration,
approximate (index-backed) Oracle search for larger tables, moving stored images out of the
vector database into object storage, and a new load-test baseline.

---

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| AI / CV | OpenCV (YuNet 2023mar, SFace 2021dec), ONNX Runtime (CPU & CUDA), NumPy |
| AI service | Python 3.11, FastAPI, Uvicorn, Pydantic, `qdrant-client`, `python-oracledb` |
| Gateway | Java 17, Spring Boot 3.2, springdoc-openapi (Swagger UI), Maven |
| Data | Qdrant 1.18 (HNSW), Oracle 26ai AI Vector Search |
| Infrastructure | Docker, Docker Compose, Podman (rootful pod, air-gapped RHEL), NVIDIA CUDA 12 / cuDNN, multi-stage builds |
| Quality | Unit, integration and live E2E tests, LFW benchmarks, k6, InfluxDB, Grafana |
| Frontend | HTML, Tailwind CSS, vanilla JavaScript |

---

## 📬 Contact

<div align="center">

**Mehmet Kaan Telli**
*Software Engineer*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mehmet-kaan-telli-aa333b208)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cyrxkaan)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:official.kaan46@gmail.com)

</div>

---

<div align="center">

*The engine measures. People decide.*

**Face Blacklist Engine** · *v3.2*

</div>
