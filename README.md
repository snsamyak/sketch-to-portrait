## Sketch to Portrait

Generates realistic face portraits from hand-drawn sketches using a pix2pix 
conditional GAN (UNet-256 generator) trained on an Indian face dataset.

### How it works
- Input: a hand-drawn face sketch (resized to 256x256)
- Model: pix2pix with UNet-based generator + PatchGAN discriminator
- Output: a photorealistic portrait with accurate facial structure

### Stack
Python · PyTorch · pix2pix (CycleGAN repo) · OpenCV · Google Colab

### Usage
1. Open inference.ipynb in Google Colab
2. Mount your Google Drive (model weights stored there)
3. Upload a sketch image when prompted
4. The generated portrait is displayed as output

