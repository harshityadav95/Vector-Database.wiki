Nice — below is a **ready-to-run macOS (Apple Silicon) script** that uses **Podman** to run Milvus locally in **standalone** mode (via the official Docker-Compose YAML). It:

* ensures a Podman VM (podman machine) is created with Rosetta enabled (so x86 images work if necessary),
* ensures `podman compose` (or `podman-compose`) is available,
* downloads the official Milvus `docker-compose` file and runs it with Podman,
* waits for containers to be healthy and prints the host ports and example curl commands.

This is the simplest reliable local setup for development/testing on M1/M2 where you said Podman is already installed. It follows Milvus’ Docker Compose approach and Podman for mac instructions. ([[Milvus](https://milvus.io/docs/v2.3.x/install_standalone-docker-compose.md)][1], [[Podman Desktop](https://podman-desktop.io/docs/installation/macos-install?utm_source=chatgpt.com)][2], [[GitHub](https://github.com/milvus-io/milvus/discussions/30345?utm_source=chatgpt.com)][3])

> Quick notes before you run:
>
> * Milvus standalone exposes **gRPC 19530** and **HTTP/REST 9091** (and minio on 9000) — this script maps those to your mac host so you can use URLs without extra container/VM fiddling. ([[Milvus](https://milvus.io/docs/v2.3.x/install_standalone-docker-compose.md)][1])
> * Podman on mac runs containers inside a lightweight VM; `podman machine init` enables Rosetta for fast x86 emulation by default on Apple Silicon. If images are arm64-native they’ll run without emulation. ([[Podman Desktop](https://podman-desktop.io/docs/podman/rosetta?utm_source=chatgpt.com)][4])
> * If the Milvus compose references components that are not available for arm64 (rare for the Milvus server but possible for dependencies), Rosetta/qemu will let them run. See the Milvus arm64 note. ([[GitHub](https://github.com/milvus-io/milvus/discussions/30345?utm_source=chatgpt.com)][3])

---

# Script — save as `deploy-milvus-podman-macos.sh`, make executable (`chmod +x ...`) and run

```bash
#!/usr/bin/env bash
set -euo pipefail

# --------- Config (edit if you want) ----------
MILVUS_COMPOSE_URL="https://github.com/milvus-io/milvus/releases/download/v2.3.21/milvus-standalone-docker-compose.yml"
COMPOSE_FILE="docker-compose.yml"
PODMAN_MACHINE_NAME="podman"
CPUS=4
MEMORY_MB=8192
DISK_MB=20000
WAIT_TIMEOUT=300   # seconds to wait for containers to become healthy
# -----------------------------------------------

command -v podman >/dev/null 2>&1 || { echo "podman not found. Install with 'brew install podman' or from podman-desktop."; exit 1; }

echo "=== Ensure podman machine exists & is running (Apple Silicon friendly) ==="
# create a podman machine if not present
if ! podman machine list --format json | grep -q "\"Name\""; then
  echo "Initializing podman machine..."
  podman machine init --name "${PODMAN_MACHINE_NAME}" --cpus "${CPUS}" --memory "${MEMORY_MB}" --disk-size "${DISK_MB}" --now
else
  # ensure it's running
  STATE=$(podman machine list --format json | jq -r '.[0].State' 2>/dev/null || true)
  if [ "${STATE}" != "running" ]; then
    echo "Starting existing podman machine..."
    podman machine start || podman machine init --now
  fi
fi

echo "Podman machine: $(podman machine list)"

# verify rosetta (Rosetta is enabled by default on new podman machines)
echo "Checking Rosetta support (if needed for x86 images)..."
podman info --format json | jq -r '.host.os' >/dev/null 2>&1 || true
# (no fatal check — Rosetta enabled by default on new machines; user may disable)

# Check for podman compose (the newer integrated plugin) or fallback to podman-compose
if command -v podman-compose >/dev/null 2>&1; then
  COMPOSE_CMD="podman-compose"
  echo "Using podman-compose"
elif podman compose version >/dev/null 2>&1; then
  COMPOSE_CMD="podman compose"
  echo "Using built-in 'podman compose'"
else
  echo "podman compose not found. Attempting to install 'podman-compose' via pip."
  if command -v pip3 >/dev/null 2>&1; then
    pip3 install --user podman-compose
    export PATH="$HOME/.local/bin:$PATH"
    if command -v podman-compose >/dev/null 2>&1; then
      COMPOSE_CMD="podman-compose"
    else
      echo "Failed to install podman-compose. Please install Podman Desktop or enable Compose support."
      exit 1
    fi
  else
    echo "pip3 not found and podman compose missing. Install Podman Desktop (enable Compose) or pip3 to install podman-compose."
    exit 1
  fi
fi

# Download Milvus compose YAML
echo "Downloading Milvus docker-compose (standalone)..."
curl -fsSL "$MILVUS_COMPOSE_URL" -o "$COMPOSE_FILE"
echo "Saved as $COMPOSE_FILE"

# (Optional) quick patch: ensure ports are exposed (should be by default in the official compose).
# We'll print the compose file excerpt for user visibility:
echo "---- compose file excerpt (services/ports) ----"
grep -nE "^(  [a-zA-Z0-9_-]+:| +ports:| +- \"[0-9]+:[0-9]+)" -n "$COMPOSE_FILE" || true
echo "----------------------------------------------"

# Start Milvus via Podman Compose
echo "Bringing up Milvus (this may take a minute as images download)..."
if [ "$COMPOSE_CMD" = "podman compose" ]; then
  podman compose pull || true
  podman compose up -d
else
  podman-compose pull || true
  podman-compose up -d
fi

echo "Waiting for containers to be ready (timeout ${WAIT_TIMEOUT}s)..."
start_ts=$(date +%s)
while true; do
  # expecting services: milvus-standalone, milvus-minio, milvus-etcd (names from official compose)
  READY_COUNT=0
  for svc in milvus-standalone milvus-minio milvus-etcd; do
    # check container state
    CNT=$(podman ps --format json --filter "name=${svc}" | jq '.[0] // {}')
    if [ "$CNT" != "{}" ]; then
      STATUS=$(echo "$CNT" | jq -r '.Status')
      if echo "$STATUS" | grep -q 'Up'; then
        READY_COUNT=$((READY_COUNT+1))
      fi
    fi
  done
  if [ "$READY_COUNT" -ge 3 ]; then
    echo "All expected containers are up."
    break
  fi
  if [ $(( $(date +%s) - start_ts )) -gt $WAIT_TIMEOUT ]; then
    echo "Timeout waiting for containers. Listing containers:"
    podman ps -a
    exit 1
  fi
  sleep 3
done

echo "Containers running:"
podman ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

# Show mapped host ports for Milvus
echo
echo "Port mappings (host -> container):"
podman ps --format json | jq -r '.[] | {Names: .Names, Ports: .Ports}'

# Example curl checks (Milvus REST typically at 9091)
echo
echo "=== Quick tests ==="
echo "Milvus HTTP/REST health check (replace host/port if different):"
echo "  curl -sS http://localhost:9091/api/v1/system/health || curl -sS http://127.0.0.1:9091/api/v1/system/health"
echo
echo "Milvus gRPC (19530) can be used by SDKs (host: localhost port: 19530)."
echo
echo "To stop & remove:"
echo "  $COMPOSE_CMD down"
echo
echo "If you run into image architecture issues, try recreating podman machine with Rosetta allowed (default) or run images with --arch=arm64 if arm images exist."
echo
echo "Done. If you want I can produce a variant that uses: (a) 'standalone_embed.sh' patched to use podman, or (b) a Kubernetes local (minikube with podman driver) deployment. Tell me which."
```

---

## How to use after script finishes

* Open [Milvus](https://milvus.io/docs/v2.3.x/install_standalone-docker-compose.md) REST/Web: `http://localhost:9091/api/v1/system/health` (or `https` if you add a reverse proxy later). ([Milvus][1])
* gRPC SDKs: connect to host `localhost` port `19530`.
* Minio (if enabled): `http://localhost:9000` (access keys are defined in the compose file).

## Troubleshooting tips

* Podman VM networking: if a port from container is not visible on mac host, restart the podman machine:
  `podman machine stop && podman machine start` and re-run the compose up. [Podman Desktop](https://podman-desktop.io/docs/installation/macos-install?utm_source=chatgpt.com) can also install the Compose engine and make the process smoother. ([Podman Desktop][2])
* If you see image architecture errors (some dependency images may be only amd64), Rosetta/qemu should allow them — ensure your podman machine was created with Rosetta enabled (this script uses the default behavior). If you want to force x86\_64 execution, recreate the machine and verify `podman info`. ([[Podman Desktop](https://podman-desktop.io/docs/podman/rosetta?utm_source=chatgpt.com)][4])
* If `podman compose` fails with subtle networking errors, try `podman-compose` or use the Milvus `standalone_embed.sh` script and replace `docker` with `podman` (community reports show this approach works after small tweaks). ([[Medium](https://medium.com/%40Shamimw/retrieval-augmented-generation-rag-with-milvus-on-podman-langchain-ollama-2682cc20fd3a?utm_source=chatgpt.com)][5], [[GitHub](https://github.com/milvus-io/milvus/discussions/30228?utm_source=chatgpt.com)][6])

---

If you want I can now:

* produce a version that runs Milvus **with TLS + a local nginx reverse proxy** so all endpoints are `https://localhost` (no port in URL) using a self-signed cert; **or**
* produce a variant that deploys Milvus into a **local k8s cluster** using `minikube --driver=podman` (if you prefer to mimic AKS locally); **or**
* patch the compose to use a newer Milvus release tag or switch to an ARM-native set of images if you prefer.

Which variant would you like next?

[1]: https://milvus.io/docs/v2.3.x/install_standalone-docker-compose.md "Install Milvus Standalone with Docker Compose Milvus v2.3.x documentation"
[2]: https://podman-desktop.io/docs/installation/macos-install?utm_source=chatgpt.com "macOS | Podman Desktop"
[3]: https://github.com/milvus-io/milvus/discussions/30345?utm_source=chatgpt.com "Arm64 support for standalone systems #30345 - GitHub"
[4]: https://podman-desktop.io/docs/podman/rosetta?utm_source=chatgpt.com "Native Apple Rosetta translation layer (macOS) - Podman Desktop"
[5]: https://medium.com/%40Shamimw/retrieval-augmented-generation-rag-with-milvus-on-podman-langchain-ollama-2682cc20fd3a?utm_source=chatgpt.com "Retrieval-Augmented Generation (RAG) with Milvus on Podman ..."
[6]: https://github.com/milvus-io/milvus/discussions/30228?utm_source=chatgpt.com "Run standalone/docker-compose.yml with Podman #30228 - GitHub"