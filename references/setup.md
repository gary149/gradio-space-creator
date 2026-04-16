# HuggingFace Space Setup Reference

## Prefer the `hf` CLI

Use the `hf` CLI over raw `curl` or Python API calls for common operations. Authentication is handled automatically. Key commands:

- `hf repos create <user/space-name> --type space --space-sdk gradio` — create a space
- `hf spaces hot-reload <user/space> -f app.py` — hot-reload changes
- `hf whoami` — check auth status

## Creating a Space

```bash
# Full repo ID required (includes username). Use --flavor for hardware at creation time.
hf repos create <user/space-name> --type space --space-sdk gradio [--flavor zero-a10g] [--exist-ok]
```

**Note**: `hf repo create` (singular) and `huggingface-cli repo create` are deprecated — use `hf repos create` (plural) with the full `user/space-name` ID.

### First-push README conflict

HF auto-generates an initial `README.md` when you create a Space. Your local repo won't have it, so the first push will fail with "fetch first". Fix:

```bash
git pull origin main --rebase --allow-unrelated-histories
# README.md will have a merge conflict — rewrite it with your version
git add README.md
GIT_EDITOR=true git rebase --continue   # --no-edit flag doesn't exist on rebase --continue
git push origin main
```

## README.md Frontmatter (required)

```yaml
---
title: My Space
emoji: 🎮
colorFrom: green
colorTo: gray
sdk: gradio
sdk_version: 6.12.0
app_file: app.py
pinned: false
short_description: Short description here
---
```

**Valid `colorFrom`/`colorTo` values**: red, yellow, green, blue, indigo, purple, pink, gray.

**Gradio 6.x SSR warning**: Gradio 6's Server-Side Rendering can hang if module-level startup is slow (e.g. loading a large model). The app binds the port but SSR never finishes compiling, so the health check times out. Workaround: pass `ssr_mode=False` to `launch()` (or set `GRADIO_SSR_MODE=false` as a Space env var, since `launch()` params are ignored on HF). Use `sdk_version: 6.12.0` (latest) — do NOT pin to Gradio 5.x.

## Hardware

```python
from huggingface_hub import HfApi
api = HfApi(token=os.environ.get("HF_TOKEN"))

# ZeroGPU (free for PRO users)
api.request_space_hardware("user/space-name", "zero-a10g")

# CPU (free)
api.request_space_hardware("user/space-name", "cpu-basic")
```

## Secrets and Environment Variables

```python
# Secrets (hidden, for tokens/keys)
api.add_space_secret("user/space-name", "HF_TOKEN", token_value)

# Environment variables (visible, for config)
api.add_space_variable("user/space-name", "GRADIO_SSR_MODE", "false")
```

Access in app: `os.environ.get("HF_TOKEN")`, `os.environ.get("GRADIO_SSR_MODE")`

**Important**: `demo.launch()` parameters set in `if __name__ == "__main__":` are **ignored on HF Spaces** — the HF runtime discovers the `demo` variable and calls `demo.launch()` itself. Use environment variables for runtime config (e.g. `GRADIO_SSR_MODE=false`).

**`GRADIO_SSR_MODE=false`** is required for `gr.Server` Spaces — without it, HF's SSR layer intercepts the root route and your custom `@app.get("/")` never serves.

## Pushing Code

Binary files (images, fonts, model weights) require Git LFS:

```bash
git lfs install
git lfs track "*.jpg" "*.png" "*.ttf" "*.safetensors"
git add .gitattributes
git add -A
git commit -m "message"
git push origin main
```

## Gated Models

If a model is gated (`gated: auto`), the user must accept terms at the model page before the token can download it. Check with:

```python
info = api.model_info("org/model-name")
print(info.gated)  # "auto", "manual", or False
```

## Hot Reload (Gradio 6.1+, experimental)

```bash
# Push local file to patch the live Space process (no rebuild)
hf spaces hot-reload user/space-name -f app.py

# Or: open interactive editor for remote file
hf spaces hot-reload user/space-name app.py
```

Uses jurigged (AST-based diffing) + Gradio's native hot-reload to patch the live Python process. Gradio demo object changes are reflected in the UI. **Use hot-reload as the default iteration method for `gr.Blocks` Spaces** — only fall back to `git push` for dependency or README changes. After hot-reload, commit normally to persist.

**`gr.Server` is NOT compatible with hot-reload** — it throws `AttributeError: 'Server' object has no attribute '_set_html_css_theme_variables'`. For `gr.Server` Spaces, always use `git push`.

## Direct URL vs Iframe

`huggingface.co/spaces/user/space-name` renders the space inside an iframe. For debugging (inspecting elements, console errors, network requests), use the direct URL instead:

```
https://<user>-<space-name>.hf.space/
```

Example: `https://victor-dlss-5-anything.hf.space/`

The direct URL is also what `gradio_client.Client` connects to.

## Checking Logs

Both endpoints are SSE streams that emit events in real time — connect once and read as they arrive, no polling needed.

```python
import requests, json

resp = requests.get(
    "https://huggingface.co/api/spaces/user/space-name/logs/run",
    headers={"Authorization": f"Bearer {token}"},
    stream=True, timeout=(10, 300),
)
for line in resp.iter_lines(decode_unicode=True):
    if line and line.startswith("data:"):
        msg = json.loads(line[5:]).get("data", "").rstrip()
        if msg:
            print(msg)
            if "Running on local URL" in msg:
                break  # app started
```

Replace `/logs/run` with `/logs/build` for build-time logs (pip install, container setup). This is much faster than sleep+poll — you see errors the instant they happen.

## Functional Testing

Logs only show startup errors — they won't catch runtime bugs in inference, output parsing, or API mismatches. Always test the space end-to-end via the Gradio Python client after the app is running.

### Basic pattern

```python
from gradio_client import Client, handle_file

client = Client("user/space-name")

# Text-only endpoint
result = client.predict(
    text_input="hello",
    api_name="/my_function"
)
print(result)

# With file input (local path or URL)
result = client.predict(
    image=handle_file("/path/to/local/test.png"),
    api_name="/predict"
)
print(result)
```

### Key rules

- **Use local files** for `handle_file()` — remote HuggingFace URLs often fail due to SSRF protection (`safehttpx` blocks `cas-bridge-direct.xethub.hf.co`). Download test files locally first with `curl` or `urllib`.
- **Set `show_error=True`** in `demo.launch()` so API errors return useful tracebacks instead of generic messages.
- **Start with small inputs** (low token counts, small images) to verify the pipeline works before testing at full scale.
- **Check both outputs** — if the function returns multiple values (e.g., markdown + raw HTML), inspect all of them to catch parsing bugs.
- **GPU spaces may timeout** — ZeroGPU has duration limits. If `predict()` raises `CancelledError` or `GPU task aborted`, reduce input size or increase `@spaces.GPU(duration=...)`.

### Discovering API endpoints

```python
client = Client("user/space-name")
client.view_api()  # prints all available endpoints with parameter types
```

### CLI testing (hf-gradio)

Discover endpoints and call them from the terminal — no install needed with `uvx`:

```bash
# List all endpoints with parameter shapes
uvx hf-gradio info user/space-name

# Call an endpoint — JSON payload maps to function parameters
uvx hf-gradio predict user/space-name /my_function '{"text_input": "hello"}'
```

File outputs are downloaded automatically. For file inputs, use the gradio FileData format: `{"path": "/local/file.png", "meta": {"_type": "gradio.FileData"}}`. For structured assertions or complex workflows, prefer the Python `gradio_client`.

### Testing after every deploy

Run the test after each push to catch regressions:

1. Push code
2. Wait for build + app startup (check logs)
3. Run `client.predict(...)` with a representative input
4. Verify the output is correct
5. If it fails, check runtime logs for the error, fix, and repeat

## Restarting / Factory Reboot

If a Space is stuck (dev mode interference, hot-reload failure, stale container):

```python
# Simple restart (keeps container, re-runs app.py)
api.restart_space("user/space-name")

# Factory reboot (rebuilds container from scratch)
import requests
requests.post(
    "https://huggingface.co/api/spaces/user/space-name/restart",
    headers={"Authorization": f"Bearer {token}"},
    json={"factory_reboot": True},
)
```

**Dev mode** can interfere with normal deploys (the Space stays on an old commit). Disable it:
```python
requests.post(
    "https://huggingface.co/api/spaces/user/space-name/dev-mode",
    headers={"Authorization": f"Bearer {token}"},
    json={"enabled": False},
)
```

## Renaming a Space

```python
api.move_repo("user/old-name", "user/new-name", repo_type="space")
# Update git remote after:
git remote set-url origin https://huggingface.co/spaces/user/new-name
```

## HF Volumes

Mount HF repos and buckets directly into the container filesystem. Two main use cases:

### Persistent Storage with Buckets

Buckets are read-write storage that persists across Space restarts. Use for user uploads, generated files, caches, databases — anything the app writes that should survive restarts.

```python
from huggingface_hub.utils import get_token
import requests

token = get_token()
space = "user/my-space"

# 1. Create a private bucket
requests.post(
    f"https://huggingface.co/api/buckets/user/my-space-storage",
    headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"},
    json={"private": True},
)

# 2. Mount it into the Space
requests.put(
    f"https://huggingface.co/api/spaces/{space}/volumes",
    headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"},
    json={"volumes": [
        {"type": "bucket", "source": "user/my-space-storage", "mountPath": "/data", "readOnly": False},
    ]},
)
# This restarts the Space. After restart, /data is persistent read-write storage.
```

In `app.py`, just use `/data` as a normal directory:
```python
import os
DATA_DIR = "/data"
os.makedirs(DATA_DIR, exist_ok=True)
# Read/write files here — they persist across restarts
```

### Mounting Repos (Models, Datasets, Spaces)

Mount model/dataset repos as read-only volumes — lazy byte-level loading means only bytes actually read are fetched.

```python
requests.put(
    f"https://huggingface.co/api/spaces/{space}/volumes",
    headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"},
    json={"volumes": [
        {"type": "model", "source": "org/model-name", "mountPath": "/volumes/my-model"},
        {"type": "bucket", "source": "user/my-storage", "mountPath": "/data", "readOnly": False},
    ]},
)
# Multiple volumes can be mounted at once
```

Volume types: `model`, `dataset`, `space` (read-only), `bucket` (read-write by default).

### Removing Volumes

```python
# Remove all volumes
requests.delete(
    f"https://huggingface.co/api/spaces/{space}/volumes",
    headers={"Authorization": f"Bearer {token}"},
)
```

### Caveats

- **Mounting restarts the Space** — volumes are applied at container boot
- **Gated repos cannot be mounted** — they block container startup. Use `snapshot_download()` instead
- **Cold starts are slow for repo volumes**: Lazy byte-level loading (HTTP range requests per read) is much slower than `from_pretrained()` with `hf_transfer`. Repo volumes are best for warm containers, not cold starts with large models
- **Bucket volumes are fast**: Buckets use Xet storage, not the lazy loading path
