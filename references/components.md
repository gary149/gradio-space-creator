# Gradio Components & Patterns Reference

## Layout

```python
with gr.Row():
    with gr.Column(scale=1):
        input_image = gr.Image(label="Upload", type="pil", elem_id="input-img")
    with gr.Column(scale=1):
        go_btn = gr.Button("Go!", elem_id="go-btn", variant="primary")
        gr.Examples(examples=[["img1.png"], ["img2.jpg"]], inputs=[input_image])

output_image = gr.Image(label="Result", type="pil", elem_id="output-img")
```

## State Management

Pass data between event handlers without showing it in UI:

```python
original_state = gr.State(None)
enhanced_state = gr.State(None)

def process(image):
    result = model(image)
    return result, image, result  # visible output + hidden states

go_btn.click(
    fn=process,
    inputs=[input_image],
    outputs=[output_image, original_state, enhanced_state],
)
```

## gr.on() — Multiple Triggers

Bind one handler to multiple triggers (button click + textbox submit, etc.):

```python
gr.on(
    triggers=[btn.click, text.submit],
    fn=handler,
    inputs=[text],
    outputs=[output],
)
```

Cleaner than calling `.click()` and `.submit()` separately. All other event kwargs (`.then()`, `api_name`, etc.) work.

## Event Chaining

Sequential operations with `.then()`:

```python
# Step 1: Update button text → Step 2: Do work → Step 3: Reset button
video_btn.click(
    fn=lambda: gr.update(value="Generating...", interactive=False),
    inputs=[], outputs=[video_btn],
).then(
    fn=heavy_function,
    inputs=[state1, state2], outputs=[file_output],
).then(
    fn=lambda: gr.update(value="Generate video", interactive=True),
    inputs=[], outputs=[video_btn],
)
```

## Output Component Gotchas

- `gr.Markdown` **collapses to zero height** when its value is empty — this breaks column layouts (the column becomes invisible). Use `gr.Textbox(interactive=False)` for output areas that must remain visible, or always set an initial value.
- `gr.Textbox` does not have `show_copy_button` — this kwarg doesn't exist in Gradio 6.10.

## Dynamic Visibility

Show/hide components based on state:

```python
video_btn = gr.Button("Download video", visible=False)

def on_generate(image):
    result = model(image)
    return result, gr.update(visible=True)  # show the button

go_btn.click(fn=on_generate, inputs=[input_image], outputs=[output_image, video_btn])

# Hide when input changes
input_image.change(
    fn=lambda: (gr.update(visible=False), None, None),
    inputs=[], outputs=[video_btn, state1, state2],
)
```

## Hidden Inputs

```python
prompt = gr.Textbox(value="default value", visible=False)
```

## gr.HTML — Head Injection & Reactive Updates

Load external JS libraries (Chart.js, D3, Three.js, etc.) via `head=`:

```python
gr.HTML(
    value=[30, 70, 45, 90],
    html_template='<canvas id="chart" width="300" height="200"></canvas>',
    head='<script src="https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js"></script>',
    js_on_load="""
    const ctx = element.querySelector('#chart');
    new Chart(ctx, { type: 'bar', data: { labels: props.value.map((_, i) => i), datasets: [{data: props.value}] } });
    """,
)
```

`head=` deduplicates by `src` — multiple components loading the same library only inject it once.

Watch for value changes with `watch()` inside `js_on_load`:

```python
gr.HTML(
    value=0,
    html_template="<div>Count: ${value}</div>",
    js_on_load="""
    watch('value', () => {
        if (props.value >= 10) trigger('submit');
    });
    """,
)
```

## Examples

**Remote URLs in examples are blocked** by SSRF protection on HF Spaces (returns 403). Use local files bundled in the repo, or text-only examples.

```python
# Input-only (fast, just fills fields)
gr.Examples(examples=[["img1.png"], ["img2.jpg"]], inputs=[input_image])

# Cached (pre-computes results, slow first time)
gr.Examples(
    examples=[["img1.png"], ["img2.jpg"]],
    inputs=[input_image],
    outputs=[output_image],
    fn=process,
    cache_examples=True,
    cache_mode="lazy",  # compute on first click, not at startup
)
```

## Accordion

```python
with gr.Accordion("Advanced Settings", open=False):
    seed = gr.Slider(label="Seed", minimum=0, maximum=2**31, step=1, value=0)
    randomize_seed = gr.Checkbox(label="Randomize seed", value=True)
```

## File Download

```python
# gr.File shows a download link
video_file = gr.File(visible=False)

def generate():
    path = create_video()
    return gr.update(value=path, visible=True)
```

## Progress

```python
@spaces.GPU(duration=85)
def process(image, progress=gr.Progress(track_tqdm=True)):
    progress(0.2, desc="Loading...")
    # tqdm progress bars are auto-tracked
    result = pipe(image=image)
    progress(0.9, desc="Post-processing...")
    return result
```

## Video Generation Pattern (PIL + ffmpeg pipe)

Fast approach: numpy compositing + raw frame pipe to ffmpeg. No temp files.

```python
import numpy as np, subprocess, tempfile

def create_video(images, fps=30):
    h, w = images[0].shape[:2]
    if w % 2: w -= 1  # h264 needs even dims
    if h % 2: h -= 1

    output = tempfile.mktemp(suffix=".mp4")
    proc = subprocess.Popen([
        "ffmpeg", "-y", "-f", "rawvideo", "-vcodec", "rawvideo",
        "-s", f"{w}x{h}", "-pix_fmt", "rgb24", "-r", str(fps), "-i", "-",
        "-c:v", "libx264", "-pix_fmt", "yuv420p", "-crf", "18", "-preset", "fast",
        output
    ], stdin=subprocess.PIPE, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

    for frame in images:
        proc.stdin.write(frame.tobytes())

    proc.stdin.close()
    proc.wait()
    return output
```

## Image Processing Tips

- **Aspect ratio**: `ar = w / h; new_w = round(1024 * ar / 16) * 16` (multiple of 16 for FLUX/diffusion models, some accept 8)
- **Even dimensions for h264**: `if w % 2: w -= 1`
- **Min size validation**: Some models require 64px minimum
- **PIL LANCZOS**: Use `Image.LANCZOS` for high-quality resizing
- **Font loading**: Bundle Inter-Bold.ttf, use `ImageFont.truetype(path, size)` with fallback to `ImageFont.load_default(size=size)`

## Streaming Output (Generator Pattern)

Use `yield` to stream partial results. Essential for LLM chat interfaces and long-running processes.

```python
def stream_response(prompt):
    tokens = []
    for token in model.generate_stream(prompt):
        tokens.append(token)
        yield "".join(tokens)   # each yield updates the output component

text_out = gr.Textbox(label="Response")
btn.click(fn=stream_response, inputs=[prompt_box], outputs=[text_out])
```

Key rules:
- Output component must support streaming: `gr.Textbox`, `gr.Markdown`, `gr.HTML`
- Only `yield` — do not mix `return` and `yield` in the same function
- Works with ZeroGPU: the entire generator runs inside the `@spaces.GPU` duration window
- For chat, use `gr.ChatInterface` or `gr.Chatbot` with `type="messages"` (Gradio 5). In Gradio 6, `type="messages"` is the default — passing it raises `TypeError`. Remove the kwarg when targeting Gradio 6+.
