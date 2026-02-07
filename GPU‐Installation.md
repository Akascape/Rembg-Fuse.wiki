# GPU Acceleration Setup Guide

This guide explains how to enable GPU acceleration using ONNX Runtime.

ONNX Runtime supports multiple execution providers for hardware acceleration.

---

## Supported GPU Providers

- **TensorrtExecutionProvider**  
  NVIDIA TensorRT (Fastest for RTX GPUs)

- **CUDAExecutionProvider**  
  NVIDIA CUDA (Standard GPU acceleration)

- **ROCMExecutionProvider**  
  AMD ROCm (Linux only)

If no GPU provider is available, ONNX Runtime automatically falls back to:

CPUExecutionProvider

---

# Installation Guide

## 1️⃣ Install ONNX Runtime (GPU Version)

```
pip install onnxruntime-gpu
```
---

# NVIDIA GPU Setup (Windows / Linux)

## Step 1 — Install CUDA Toolkit

Download CUDA from: https://developer.nvidia.com/cuda-downloads

Install a CUDA version compatible with your ONNX Runtime build.

After installation, verify:

nvcc --version

---

## Step 2 — Install cuDNN (Required for CUDAExecutionProvider)

Download cuDNN from: https://developer.nvidia.com/cudnn

Choose:
- cuDNN 9
- Version matching your CUDA major version (e.g., CUDA 12.x)
- Correct OS (Windows x64 or Linux)

### Install cuDNN

Extract the archive and copy files into your CUDA directory:

bin/      →  CUDA/bin/
include/  →  CUDA/include/
lib/      →  CUDA/lib/

Ensure the CUDA `bin` folder is added to your system PATH.

Restart your terminal after installation.

---

## Step 3 — (Optional) Install TensorRT for Maximum Performance

TensorRT provides faster inference on supported RTX GPUs.

Download from: https://developer.nvidia.com/tensorrt

Requirements:
- NVIDIA GPU (RTX recommended)
- CUDA installed
- cuDNN installed

After installation, add TensorRT `lib` directory to your system PATH.

If TensorRT is not installed, the provider will fail with:

nvinfer_10.dll is missing

---

# AMD GPU Setup (Linux Only)

Install ROCm from: https://rocmdocs.amd.com/

Then install ONNX Runtime built with ROCm support.

ROCm is not supported on Windows.

---

# Verify GPU Acceleration

Run:
```python
import onnxruntime as ort
print(ort.get_available_providers())
```

Expected output example:

['CUDAExecutionProvider', 'CPUExecutionProvider']

Or if TensorRT is available:

['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']

---

# Common Errors

### Error: cudnn64_9.dll is missing

Cause:
- cuDNN not installed
- Incorrect cuDNN version
- CUDA bin not added to PATH

---

### Error: nvinfer_10.dll is missing

Cause:
- TensorRT not installed
- TensorRT lib directory not added to PATH

---

### GPU Not Being Used

If GPU providers fail to initialize, ONNX Runtime automatically falls back to CPU.

You can explicitly control providers:
```python
import rembg

session = rembg.new_session(
    "u2netp",
    providers=[
        "TensorrtExecutionProvider",
        "CUDAExecutionProvider",
        "CPUExecutionProvider"
    ]
)
```
---

# Notes

- All GPU providers require correct driver, runtime libraries, and version compatibility.
- Version mismatches between CUDA, cuDNN, and TensorRT are the most common cause of failure.
- CPU execution works on all systems without additional dependencies.
