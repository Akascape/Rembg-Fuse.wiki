# Rembg-Fuse Troubleshooting Guide

Welcome to the Rembg-Fuse troubleshooting wiki. This guide helps you resolve common installation and setup errors.

## ➤ Installation Instructions

Before troubleshooting, ensure you've followed the standard installation process:
- [Installation Guide](https://github.com/Akascape/Rembg-Fuse?tab=readme-ov-file#%EF%B8%8F-how-to-install) in the main repository
- [Video Tutorial](https://youtu.be/Lv8DGq7qbx4) for visual walkthrough

## ➤ Python Installation

### Requirements
- **Download Source**: Only use the official [Python downloads page](https://www.python.org/downloads/)
- **Version Compatibility**: Python 3.11 to 3.13 (versions 3.14+ are not supported)

### Version Mismatch Fix
If you have an incompatible Python version:
1. Uninstall your current Python installation
2. Download a stable version like [Python 3.12](https://www.python.org/downloads/release/python-31212/)
3. Reinstall and verify compatibility

## ➤ Automatic Setup Issues

### Setup UI Not Appearing
Try these alternatives:
1. Open the setup via the Rembg Fuse menu in DaVinci Resolve
2. Navigate to the Rembg folder and run `rembg_manager.py` directly ([How to open Python files](https://www.wikihow.com/Open-a-Python-File))

### Manual Installation

If automatic setup fails, follow these steps:

#### Install Rembg Package
Run one of the following commands in your terminal or command prompt:

```bash
pip install rembg
```

Or if the above doesn't work:

```bash
python -m pip install rembg
```

Or for Python 3:

```bash
python3 -m pip install rembg
```

**Optional GPU Support:**
- CUDA: `pip install rembg[gpu]`
- AMD/ROCm: `pip install rembg[rocm]`
If these packages doesn't work, switch to the standard rembg installation.

#### Download AI Models
1. Open your terminal/command prompt and type:
```bash
python
```

2. Press Enter, then paste:
```python
import rembg
rembg.new_session("model_name")  # Replace with actual model name
```

3. **Important**: Add the model name to the [models.txt](https://github.com/Akascape/Rembg-Fuse/blob/main/Rembg/models.txt) file

## ➤ Processing Errors

### Python Executable Not Found (Windows)

**Error**: "Windows can't find pythonw"

**Solution** (requires Rembg-Fuse v0.3+):
1. Open the Rembg Fuse node in DaVinci Resolve
2. Click the **Python Path** option
3. Change `pythonw` to `python`

**Alternative**:
1. Click **Browse** and select `python.exe` (or `pythonw.exe` if available)
2. To find your Python installation directory, run in cmd:
```bash
where python
```
<img width="608" height="422" alt="image" src="https://github.com/user-attachments/assets/df41885a-0859-4792-906f-a2c6cfaf77c0" />

### Image Save Errors

**Error**: "Rembg-Fuse cannot save temp input image"

**Possible Cause**: DaVinci Resolve has limitations with certain image dimensions, particularly 4K vertical formats or higher resolutions.

**Solution**: Scale down the image to a supported resolution or try different aspect ratios.

## ➤ GPU Support Not working

You have to install some dependencies to use the GPU-Acceleration: [wiki/GPU-Installation](https://github.com/Akascape/Rembg-Fuse/wiki/GPU%E2%80%90Installation)

### Check the official GPU documentation for rembg: 

CUDA: https://github.com/danielgatis/rembg?tab=readme-ov-file#gpu-support-nvidiacuda

ROCm: https://github.com/danielgatis/rembg?tab=readme-ov-file#gpu-support-amdrocm


## ➤ Uninstalling Rembg

### Remove Downloaded Models
1. Open `rembg_manager.py`
2. Click **Manage Rembg Models**
3. Click **Open Model Folder** at the bottom
4. Delete unwanted `.onnx` model files

### Uninstall Rembg Package
Use the uninstall button in `rembg_manager.py`, or run this command:

```bash
pip uninstall rembg
```

## ➤ Additional Support

If issues persist after following this guide:
- Check the [GitHub Issues](https://github.com/Akascape/Rembg-Fuse/issues) page
- View plugin logs in DaVinci Resolve: `Fusion page → Workspace → Console`
- Ensure **Disable Logging** is unchecked in the Fuse settings

