# DGFL: Dual-Grid Fourier Learning for Underwater Image Enhancement

## 📚 Introduction

Official implementation of **DGFL**, a compact underwater image enhancement network that reduces window-placement sensitivity through shared Fourier filtering on two spatially offset grids.

## 📖 Abstract

Local Fourier processing supports regional correction in underwater image enhancement, but its response depends on where the transform windows are placed. Shifting the window origin changes the spatial support of the spectral operator even when the input and learned parameters remain fixed. We study this window-placement sensitivity and introduce Dual-Grid Fourier Learning (DGFL), a compact network that uses a shared spectral filter on two grids offset by half a window. The resulting corrections are aligned and used in two ways: fixed window-position weights fuse them into a spectral feature, while their normalized disagreement guides directional spatial modulation. The same dual-grid filtering and fusion are applied in the feed-forward path. On UIEB, across four tested inference-time origins, the standard deviation of dataset-level PSNR decreases from 0.101 to 0.009 dB, while the mean per-image PSNR standard deviation decreases from 0.116 to 0.021 dB. Evaluations on three paired benchmarks and two non-reference datasets also show competitive enhancement quality with 0.5 million parameters. These results support dual-grid Fourier learning as a compact design for reducing window-placement sensitivity under the evaluated four-origin protocol.

## 🏗️ Architecture

![DGFL Framework](DGFL-framework.png)
