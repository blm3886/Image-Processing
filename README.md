# 🖼️ Image Processing — Subsampling, Quantization & Scaling

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Java_Swing-007396?style=for-the-badge&logo=java&logoColor=white)
![From Scratch](https://img.shields.io/badge/Algorithms-from_scratch-8b5cf6?style=for-the-badge)
![Course](https://img.shields.io/badge/USC-Multimedia_Systems-990000?style=for-the-badge)

> Chroma **subsampling**, **quantization**, **scaling**, and **antialiasing** — implemented **from scratch in pure Java**, with no image-processing libraries. A hands-on exploration of how lossy-compression choices visibly change images and video.

---

## 🎬 Demo

**Processed output** — original (left) vs. subsampled / quantized / scaled (right):

https://user-images.githubusercontent.com/97884167/194515996-5c72e2a4-32ab-42b1-8f92-fce188288e6d.mp4

**Source input:**

https://user-images.githubusercontent.com/97884167/194516107-6989ca62-4e2b-457b-b765-21b2909e0621.mp4

![result](https://github.com/blm3886/Image-Processing/blob/main/result.png)

---

## ✨ What it does

Every step below is hand-coded — the colorspace math, the resampling, and the filtering all operate directly on raw pixel arrays:

- 🎨 **RGB → YUV** colorspace conversion using explicit conversion matrices
- 📉 **Chroma subsampling** of the **Y**, **U**, and **V** channels independently (along the width), each from `1` (none) to `n`
- 🔢 **Quantization** of pixel values to a chosen level `Q`
- 🔍 **Scaling** of the output by independent width/height factors `Sw`, `Sh` (both `< 1.0`)
- 🪄 **Antialiasing** via an optional prefilter (`A = 0/1`) to reduce aliasing when downscaling
- 🖥️ **Side-by-side viewer** (Java Swing) showing the original and processed images together

## 🔬 Processing pipeline

```
RGB input  →  YUV  →  subsample Y/U/V  →  adjust for display
           →  back to RGB  →  scale (Sw, Sh, ±antialias)  →  display
```

1. Read the raw image in planar 8-bit RGB
2. Convert to YUV space
3. Subsample the Y, U, V channels
4. Adjust the subsampled data for display
5. Convert back to RGB
6. Scale the RGB image by `Sw` & `Sh`, honoring the antialiasing flag
7. Render original vs. processed side-by-side

## 🧩 Programs

| File | Purpose | Invocation |
|------|---------|------------|
| [`ImageDisplay.java`](ImageDisplay.java) | Full pipeline: subsample → scale → antialias → display | `java ImageDisplay <img.rgb> Y U V Sw Sh A` |
| [`SubSampleQuan.java`](SubSampleQuan.java) | Subsampling **+ quantization** variant | `java SubSampleQuan <img.rgb> Y U V Q` |

### Parameters

| Param | Type | Meaning |
|-------|------|---------|
| `img.rgb` | file | Raw **8-bit-per-channel RGB**, planar, HD (1920×1080) |
| `Y` `U` `V` | int ≥ 1 | Subsampling factor per channel (`1` = none, `n` = every n-th sample along width) |
| `Sw` `Sh` | float `<1.0` | Independent output width / height scale factors |
| `A` | `0`/`1` | Antialiasing prefilter off / on |
| `Q` | int | Quantization level (`SubSampleQuan` only) |

## ▶️ Build & Run

```bash
# compile
javac ImageDisplay.java

# example: 2× chroma subsampling on all channels, half-size, antialiased
java ImageDisplay lake.rgb 2 2 2 0.5 0.5 1

# quantization variant
javac SubSampleQuan.java
java SubSampleQuan miamibeach.rgb 2 2 2 4
```

Sample raw images are included: [`lake.rgb`](lake.rgb) and [`miamibeach.rgb`](miamibeach.rgb) (both 1920×1080).

## 🛠️ Tech

`Java` · `AWT` · `Swing` · raw planar RGB I/O · hand-written RGB↔YUV, resampling & filtering

## 📚 Context

Graduate **Multimedia Systems Design** coursework at the University of Southern California — the goal was to understand, by building them, how subsampling and quantization trade file size against perceptible quality.

---

<sub>Part of <a href="https://github.com/blm3886">@blm3886</a>'s project portfolio.</sub>
