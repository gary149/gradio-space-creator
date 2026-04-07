# Gradio Styling & Theming Reference

## Theme Setup

In Gradio 6.0+, pass `theme=` and `css=` to `demo.launch()`, not `gr.Blocks()`:

```python
theme = gr.themes.Base(
    primary_hue=gr.themes.colors.green,
    secondary_hue=gr.themes.colors.green,
    neutral_hue=gr.themes.colors.gray,
    font=gr.themes.GoogleFont("Press Start 2P"),
).set(
    body_background_fill="#0a0a0a",
    body_background_fill_dark="#0a0a0a",
    block_background_fill="#111111",
    block_background_fill_dark="#111111",
    block_border_color="#76B90033",
    block_border_color_dark="#76B90033",
    block_label_text_color="#76B900",
    block_label_text_color_dark="#76B900",
    body_text_color="#cccccc",
    body_text_color_dark="#cccccc",
    button_primary_background_fill="#76B900",
    button_primary_text_color="#000000",
    input_background_fill="#1a1a1a",
    input_border_color="#76B90044",
    border_color_accent="#76B900",
    border_color_primary="#333333",
    background_fill_secondary="#111111",
    table_border_color="#333333",
    background_fill_primary="#0f0f0f",
    shadow_drop="none",
    shadow_drop_lg="none",
    checkbox_background_color="#1a1a1a",
    checkbox_background_color_selected="#76B900",
    slider_color="#76B900",
)

with gr.Blocks() as demo:
    ...

demo.launch(theme=theme, css=css)
```

### Built-in Themes (Gradio 6.10+)

Gradio ships several ready-made themes. Use directly or as a starting point:

```python
theme=gr.themes.Default()    # standard Gradio look
theme=gr.themes.Soft()       # rounded corners, muted palette
theme=gr.themes.Monochrome() # grayscale
theme=gr.themes.Glass()      # frosted-glass look
theme=gr.themes.Neon()       # bright accents on dark background
theme=gr.themes.Cyberpunk()  # high-contrast neon grid aesthetic
theme=gr.themes.Ember()      # warm orange/stone tones
```

All accept `primary_hue`, `secondary_hue`, `neutral_hue`, and `font` kwargs like `Base`.

### Known Invalid Theme Properties

These will cause `TypeError` — do NOT use:
- `color_accent_dark`
- `color_accent`

Always set both `_dark` variants for dark themes.

## Custom CSS

```python
css = """
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

/* Container */
.gradio-container {
    background: #0a0a0a !important;
    max-width: 900px !important;  /* NEVER use fixed width — breaks mobile */
    margin: 0 auto !important;
    padding-top: 30px !important;
}

/* Override Gradio neutral colors for dark themes (eliminates all white) */
* {
    --neutral-50: #1a1a1a !important;
    --neutral-100: #222222 !important;
    --neutral-200: #333333 !important;
}

/* Component-specific overrides */
.gallery-item { border-color: #333 !important; background: #111 !important; }
.label-wrap { background: #111 !important; }
.upload-area { border-color: #76B90044 !important; }
.block { border-color: #76B90033 !important; }
.progress-bar { background-color: #76B900 !important; }
.progress-bar-wrap { background-color: #1a1a1a !important; }
.eta-bar { background-color: #76B90033 !important; }
footer { font-size: 0.8em !important; }

/* Glowing title */
.main-title h1 {
    text-align: center;
    font-family: 'Press Start 2P', monospace !important;
    color: #9aff00 !important;
    text-shadow: 0 0 15px #9aff00, 0 0 40px #76B900, 0 0 80px #76B90044;
}

/* Gradient button */
#go-btn {
    background: linear-gradient(135deg, #76B900, #9aff00) !important;
    color: black !important;
    font-weight: bold;
    border: 2px solid #9aff00 !important;
    box-shadow: 0 0 20px #76B900aa, inset 0 0 10px #ffffff22;
}
#go-btn:hover { box-shadow: 0 0 35px #76B900; }
"""
```

### Attaching CSS to a theme object

```python
theme = gr.themes.Neon()
theme.custom_css = """
    .gradio-container { max-width: 900px !important; margin: 0 auto !important; }
"""
# CSS travels with the theme — useful when sharing theme objects across files
with gr.Blocks() as demo:
    ...
demo.launch(theme=theme)
```

`theme.custom_css` is merged with any `css=` argument passed to `gr.Blocks`.

## Critical Pitfalls

1. **Mobile breakage**: NEVER use `width: 900px !important` — always `max-width` only
2. **Pure white elimination**: Override `--neutral-50/100/200` CSS vars. Check gallery borders, accordion headers, upload areas, progress bars
3. **`!important` everywhere**: Gradio's built-in styles are aggressive. Always use `!important` for overrides
4. **Elem IDs**: Assign `elem_id="my-id"` to components, then target with `#my-id` in CSS
5. **Image component height**: Constrain input images with `max-height` on the `img` inside the component:
   ```css
   #input-img { max-height: 300px; }
   #input-img img { max-height: 300px; object-fit: contain; }
   ```
6. **Output image unconstrained**: Let output images fill width:
   ```css
   #output-img .image-frame img { width: 100% !important; height: auto !important; max-height: none !important; }
   ```

## Bundling Fonts

Download font files and include them in the repo (needs LFS for binary files). Reference from CSS with `@import url(...)` for Google Fonts, or use `ImageFont.truetype()` in PIL code for image overlays.
