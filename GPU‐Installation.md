# CUDA/cuDNN Setup Guide for Rembg GPU Acceleration

## What You Need to Do

Install cuDNN through pip (easiest):

```bash
pip install cuda-runtime cudnn
```

Then verify:
```bash
python -c "import rembg; rembg.new_session('u2netp'); print('✅ GPU Acceleration Ready!')"
```

### Option 2: Manual cuDNN Installation

1. **Download cuDNN**:
   - Go to: https://developer.nvidia.com/cudnn
   - Sign in (create account if needed)
   - Download: cuDNN 9.x for Windows (should match your CUDA version)
   - Recommended: cuDNN 9.6.0 or latest 9.x

2. **Extract and Install**:
   - Extract the zip file
   - Copy files to your Python directory:
     ```
     C:\Users\acer\AppData\Local\Programs\Python\Python312\
     ```
   - Copy `cudnn64_9.dll` to `Lib\site-packages\onnxruntime\capi\`

3. **Verify Installation**:
   ```bash
   python -c "import onnxruntime as ort; print(ort.get_available_providers())"
   ```
   Should show: `['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']`

### Option 3: Using NVIDIA CUDA Toolkit
1. Download NVIDIA CUDA Toolkit 12.x
2. Download matching cuDNN
3. Follow installation steps in their documentation

## After Installation

1. **Restart DaVinci Resolve** completely
2. **Process a frame** with the Rembg fuse
3. **Check console output** - should show:
   ```
   [INFO] Available ONNX providers: ['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']
   [INFO] GPU detected: NVIDIA CUDA will be used
   ```

## Need Help?

If you see:
- `cudnn64_9.dll not found` → cuDNN not installed
- `CUDA not available` → CUDA Toolkit missing
