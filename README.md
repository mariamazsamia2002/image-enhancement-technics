Image Enhancement Techniques Applied to Medical Images

---

## 📌 What This Project Is About

In medical imaging, a raw X-ray or scan image is often not clear enough for proper diagnosis.
Dark regions might hide important details, and subtle abnormalities can be easy to miss.
This project explores **4 image enhancement techniques** — 2 from each method category —
and applies them to a real **COVID-19 pneumonia chest X-ray** to see how each one
changes what is visible in the image.

---

## 🖼️ Medical Image Used

- **Type:** Frontal Chest X-Ray (PA view)
- **Patient Condition:** COVID-19 Pneumonia
- **Why this image?** COVID-19 causes ground-glass opacities in the lung fields
  that can be subtle and hard to detect in the original image.
  Enhancement techniques help make these opacities more visible.

---

## 🔬 Enhancement Methods & Techniques

### Method 1 — Histogram-Based

| Technique | How It Works |
|-----------|-------------|
| **Histogram Equalization (HE)** | Spreads all pixel values globally across the full 0–255 range to increase contrast |
| **CLAHE** | Divides the image into 8×8 tiles and equalises each tile locally with a clip limit to prevent noise |

### Method 2 — Spatial Domain

| Technique | How It Works |
|-----------|-------------|
| **Gamma Correction (γ=1.8)** | Applies power-law transform to brighten dark regions: `I_out = I_in ^ (1/γ)` |
| **Unsharp Masking (σ=1.5, k=1.2)** | Sharpens edges by subtracting a blurred copy: `sharp = (1+k)·orig − k·blur` |

---

## 📊 Results Summary

| Technique | Mean Brightness | Contrast (Std) | PSNR (dB) | Best For |
|-----------|:-:|:-:|:-:|--------|
| Original | 41.5 | 64.0 | — | — |
| Histogram Equalization | 108.0 (+67) | 81.6 (+18) | 9.97 | Quick global contrast boost |
| CLAHE | 54.2 (+13) | 65.5 (+1.5) | 23.48 | Medical images — lung opacities |
| Gamma Correction | 66.0 (+25) | 72.8 (+9) | 18.86 | Underexposed / dark images |
| Unsharp Masking | 42.7 (+1) | 67.2 (+3) | 28.80 | Sharpening edges and fine detail |

> 📌 **Higher PSNR** = image stayed closer to original (less distortion)
> 📌 **Higher Std** = more contrast and detail visible

---

## 🔍 Key Differences Explained

### Histogram Equalization vs CLAHE
- **HE** applies one global transformation — it dramatically increases brightness (+67)
  but over-brightens bone regions and can wash out subtle COVID opacities.
  PSNR = 9.97 dB (most aggressive change).
- **CLAHE** works tile by tile with a clip limit — subtler, more controlled enhancement (+13).
  The COVID ground-glass opacities become more visible without destroying bright bone areas.
  PSNR = 23.48 dB. This is the **preferred technique for chest X-rays**.

### Gamma Correction vs Unsharp Masking
- **Gamma Correction** brightens the whole image using a smooth nonlinear curve —
  dark lung fields get brighter while already-bright bones are less affected.
  Useful when the image is underexposed. PSNR = 18.86 dB.
- **Unsharp Masking** barely changes brightness (+1) but significantly sharpens
  rib edges, vessel walls, and lesion boundaries.
  Highest PSNR = 28.80 dB — most faithful to the original.
  Best choice when you need structural clarity without altering tonal values.

---

## 🚀 How to Run the Code

### Option 1 — Google Colab (Recommended)
1. Open `Class2_task.ipynb` in Google Colab
2. Run all cells from top to bottom
3. When prompted, upload your chest X-ray image
4. Output figures will be displayed and saved automatically

### Option 2 — Local Machine
```bash
# Install dependencies

pip install opencv-python-headless numpy matplotlib scikit-image

# Run the script
python medical_image_enhancement.py --image your_xray.png --out results/
```

---

---
