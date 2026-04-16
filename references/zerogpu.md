# ZeroGPU Reference

## Overview

ZeroGPU dynamically allocates GPUs on HuggingFace Spaces. Uses NVIDIA H200 (70GB vRAM). Free for PRO users.

## Setup

Set hardware to `zero-a10g` (the API identifier — the actual GPU is an NVIDIA H200). Decorate GPU functions with `@spaces.GPU`:

```python
import spaces  # MUST be FIRST — before torch, torchaudio, or any CUDA-dependent package

# Load model at module level (runs once at startup, before GPU allocation)
pipe = SomePipeline.from_pretrained("model-id", torch_dtype=torch.bfloat16, low_cpu_mem_usage=True)
pipe.to("cuda")

@spaces.GPU(duration=85)  # max seconds of GPU time per call
def inference(image, prompt, progress=gr.Progress(track_tqdm=True)):
    # GPU is allocated only during this function
    result = pipe(prompt=prompt, image=image).images[0]
    return result
```

## Key Rules

1. **`import spaces` MUST be first**: Import `spaces` before `torch`, `torchaudio`, or any package that loads CUDA at import time. `spaces` monkey-patches CUDA hooks — if anything loads CUDA before it, you'll get `OSError: libcudart.so.X: cannot open shared object file: No such file or directory` at startup, even on ZeroGPU.
2. **Model loading at startup**: Load models at module level, NOT inside `@spaces.GPU` functions. ZeroGPU packs tensors once at startup.
3. **Duration limit**: Default 60s, max ~120s. Set `duration=85` for heavy models.
4. **No GPU outside decorated functions**: All CUDA operations must be inside `@spaces.GPU` functions.
5. **Progress tracking**: Use `progress=gr.Progress(track_tqdm=True)` parameter to show progress bars during inference.
6. **`low_cpu_mem_usage=True`**: Always pass this to `from_pretrained()` for large models — avoids doubling peak RAM during weight loading.
7. **`trust_remote_code=True`**: Required for models with custom architectures (MXFP4 quantization, custom attention, etc.). Without it, transformers' built-in weight conversion may call raw CUDA at module level, which ZeroGPU blocks. The model's own code handles device placement correctly.

## requirements.txt for GPU Spaces

**In transformers 5.x, use `dtype=` instead of `torch_dtype=`** (the old kwarg still works but emits a deprecation warning).

**Always check the model's required transformers version.** Newer architectures (Qwen 3.5, etc.) need transformers 5.x+. If you see `KeyError` on `model_type` at runtime, upgrade transformers or install from source (`pip install git+https://github.com/huggingface/transformers.git`).

Pin versions matching the model's needs — **except torch** (see warning below):

```
accelerate==1.13.0
diffusers==0.37.0
huggingface_hub==1.5.0
sentencepiece==0.2.1
protobuf==3.20.3
transformers==5.3.0
torch
spaces
```

### torch pinning warning

**Do NOT pin a specific torch version** (e.g. `torch==2.9.1`). The HF build system pre-installs torch in a cached Docker layer (currently 2.6.0). Pinning a different version may silently fail — pip sees the cached version satisfies the `torch<=X` constraint the build system adds, and skips the upgrade. Leave torch unpinned or omit it entirely.

**Same applies to `torchaudio` and `torchvision`** — they must match the installed torch version. Pinning a mismatched version (e.g. `torchaudio==2.11.0` when torch is `2.9.1`) causes `OSError: libcudart.so.X: cannot open shared object file` at import time. Omit torchaudio/torchvision from requirements.txt and let them be pulled in by the model's own deps, or pin them only if you know the exact torch version in use.

### accelerate is required

**Always include `accelerate`** in requirements.txt. Without it, `device_map="cuda"` in `from_pretrained()` raises `NotImplementedError`. This is easy to miss because `accelerate` is not a direct import in most app code.

### AOTI warning

**Do NOT use `spaces.aoti_blocks_load()`** — it requires PyTorch 2.8+ but the ZeroGPU runtime provides 2.6.0. You'll get `RuntimeError: ZeroGPU AoTI requires PyTorch 2.8+`.

### Attention backend warning

**Do NOT call `set_attention_backend("flash_3")`** — the string `flash_3` is invalid (correct name is `_flash_3`), and even `_flash_3` may not be installed in the runtime. Safest to skip setting any attention backend — the default works fine.

## Patching Libraries

Some models need custom patches to diffusers/transformers. Apply at startup before importing the patched module:

```python
def apply_patch():
    import diffusers
    site_packages = os.path.dirname(diffusers.__file__)
    patch_file = os.path.join(os.path.dirname(__file__), "my.patch")
    subprocess.run(
        ["patch", "-p2", "--forward", "--batch"],
        cwd=os.path.dirname(site_packages),
        stdin=open(patch_file),
        capture_output=True, text=True,
    )

apply_patch()
# NOW import the patched pipeline
from diffusers.pipelines.custom import CustomPipeline
```

## CPU-Only Spaces (API Client Pattern)

If the space doesn't need its own GPU (calls another space or Inference API):

```python
from huggingface_hub import InferenceClient

client = InferenceClient(provider="fal-ai", token=os.environ.get("HF_TOKEN"))
result = client.image_to_image(image=img, prompt=prompt, model="org/model")
```

No `@spaces.GPU` needed. Runs on free CPU. Requires HF_TOKEN secret with appropriate access.

## Calling Other Spaces via API

```python
from gradio_client import Client, handle_file

client = Client("org/space-name")
result = client.predict(
    prompt="hello",
    image=handle_file("/path/to/image.png"),
    api_name="/generate"
)
```

**Warning**: Gallery inputs via gradio_client are unreliable. Prefer `gr.Image` inputs or use InferenceClient instead.

## gradio.Server (Custom Frontend, Gradio 6.10+)

> **ZeroGPU quota fix (Gradio 6.12+)**: Prior to 6.12, `gr.Server` spaces didn't perform the `x-ip-token` handshake, so ZeroGPU quota wasn't attributed to the requesting user — anonymous quota was consumed instead, causing fast exhaustion. Since 6.12, `@gradio/client` handles the handshake automatically on `Client.connect()`. Always use `sdk_version: 6.12.0` or later for `gr.Server` ZeroGPU spaces.

`gr.Server` provides Gradio's backend engine (queue, ZeroGPU, MCP) with no built-in UI — you write your own HTML/JS frontend. It inherits from FastAPI, so all FastAPI methods work directly (`.get()`, `.post()`, `.websocket()`, `StaticFiles`, middleware, etc.).

On HF Spaces, assign it to `demo` — the runtime recognizes it the same as `gr.Blocks`.

### CRITICAL: `@spaces.GPU` and `@app.api` must be SEPARATE functions

**Do NOT stack** `@spaces.GPU` and `@app.api` on the same function. The Gradio queue bypasses the GPU wrapper, causing `CUDA error: no CUDA-capable device`. Put `@spaces.GPU` on a separate inference function, and have the `@app.api` endpoint call it.

### Working pattern

```python
import spaces
from gradio import Server
from fastapi.responses import HTMLResponse

app = Server()

# Load model at module level — same rule as Blocks
pipe = SomePipeline.from_pretrained("model-id", torch_dtype=torch.bfloat16, device_map="cuda")

# GPU function — SEPARATE from the API endpoint
@spaces.GPU(duration=85)
def run_inference(prompt):
    return pipe(prompt).images[0]

# API endpoint — calls the GPU function
@app.api(name="generate")
def generate(prompt: str) -> str:
    image = run_inference(prompt)
    # ... encode and return
    return result

# Serve your custom frontend
@app.get("/", response_class=HTMLResponse)
async def homepage():
    with open("index.html", "r") as f:
        return f.read()

demo = app

if __name__ == "__main__":
    demo.launch(show_error=True, ssr_mode=False)
```

### HF Spaces deployment requirements

1. **Set `GRADIO_SSR_MODE=false` as a Space environment variable** — without this, HF's SSR layer intercepts the root route and your `@app.get("/")` never serves. Set it via:
   ```python
   api.add_space_variable("user/space-name", "GRADIO_SSR_MODE", "false")
   ```
2. **`if __name__` launch params are IGNORED** — HF runtime discovers `demo` and calls `demo.launch()` itself. The `ssr_mode=False` in your code is never executed. Always use the env var above instead.
3. **Hot-reload does NOT work** with `gr.Server` — it throws `AttributeError: 'Server' object has no attribute '_set_html_css_theme_variables'`. Always use `git push` for changes (triggers full rebuild).
4. **Frontend JS connects via `@gradio/client` CDN**:
   ```js
   import { Client } from "https://cdn.jsdelivr.net/npm/@gradio/client/dist/index.min.js";
   const client = await Client.connect(window.location.origin);
   const result = await client.predict("/generate", { prompt: "a cat" });
   ```
5. **MCP**: Use `@app.mcp.tool()` / `.resource()` / `.prompt()` (requires `pip install "gradio[mcp]"` and `launch(mcp_server=True)`)

### When to use

Use `gr.Server` when you need a fully custom HTML/JS/React frontend but still want ZeroGPU, Gradio's queue, or MCP. Use `gr.Blocks` for everything else — it's simpler, has more examples, and supports hot-reload.
