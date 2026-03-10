# sketch-style-transfer
Sketch-to-image pipeline that preserves original composition via ControlNet Lineart while applying custom art styles (watercolor, illustration) through LoRA fine-tuning on Stable Diffusion v1.5.

## Results

### Watercolor
![watercolor full](assets/watercolor1.png)
![watercolor detail](assets/watercolor2.png)

### Illustration
![illustration full](assets/illustration1.png)
![illustration detail](assets/illustration2.png)

## Pipeline
- **Stable Diffusion v1.5** — base text-to-image generation
- **ControlNet Lineart** — enforces sketch composition throughout diffusion steps
- **LoRA** — applies target art style (watercolor / illustration) via lightweight fine-tuning

## Dataset
- **Watercolor**: 100 images crawled from Wikimedia Commons (public domain)
    - watercolor dataset example
![dataset example watercolor](assets/dataset_example_watercolor.png)
- **Illustration**: 100 images crawled from いらすとや (commercial use permitted)
    - illustration dataset example
![dataset example illustration](assets/dataset_example_illustration.png)
- Auto-labeled with BLIP, structured with trigger words (`wc_style`, `il_style`)

## Training
| Parameter | Value |
|---|---|
| Base model | Stable Diffusion v1.5 |
| Resolution | 512px |
| Batch size | 1 (Gradient Accumulation: 4) |
| Learning rate | 1e-4 |
| Max steps | 1500 |
| Environment | Google Colab (T4 GPU) |