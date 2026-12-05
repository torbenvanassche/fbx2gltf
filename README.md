# FBX → GLB Converter

A lightweight Python GUI tool to batch convert FBX files to GLB format, preserving materials, optionally removing textures to reduce file size, and adding custom metadata for tracking.

On Windows x64, download and run the standalone executable from [GitHub Releases](https://github.com/torbenvanassche/fbx2gltf/releases). It includes Python, the Python dependencies, and the FBX2glTF converter.

---

## Features

* Convert one FBX file or batch convert a folder and its subfolders.
* Optionally keep or remove materials.
* Optionally strip textures to reduce file size.
* Add custom metadata (`extras`) to GLB files (e.g., `"origin": "synty dark fantasy"`).
* Multithreaded conversion with progress bar and status messages.
* Dependency checker for Python packages and external `fbx2gltf` tool.
* Thread-safe GUI with Tkinter.
* Restore the input path, output folder, and conversion options when the app reopens.

---

## Requirements for running from source

* Python 3.11+
* [`pygltflib`](https://pypi.org/project/pygltflib/)
* [`fbx2gltf`](https://github.com/facebookincubator/FBX2glTF) (add to PATH or use absolute path)

---

## Installation

1. Clone the repository:

```powershell
git clone https://github.com/torbenvanassche/fbx2gltf.git
Set-Location fbx2glb-converter
```

2. Install Python dependencies:

```powershell
python -m pip install pygltflib
```

3. Download `fbx2gltf.exe` and place it in the same folder as the script or add it to your PATH.

---

## Usage

1. Launch the standalone executable or run the script:

```powershell
python .\main.py
```

2. Select an input with **File…** or **Folder…**, then choose an **Output Folder**. Folder conversion preserves the input's subfolder structure.
3. Optionally configure:

   * Keep Materials / Remove Textures
   * Add custom metadata in JSON (default includes `"origin": "origin_of_files"`).
4. Click **Convert FBX**.
5. If an output file already exists, choose **Skip**, **Replace**, or **Keep Both**. **Keep Both** saves the new file with a numbered suffix. You can apply your choice to the remaining conflicts in the batch.
6. **Conversion Results** lists the converted, skipped, and failed files. Use **Open Output Folder** to see the files or **View Results** to reopen the latest report.

---

### Example Custom Data

```json
{
    "origin": "origin_of_files",
    "author": "YourName"
}
```

This metadata is saved in the GLB's `extras` property and can be read in Godot, Blender, or other GLTF tools.

## Building the Windows executable

From the repository root with 64-bit Python on Windows, run:

```powershell
python -m pip install PyInstaller pygltflib
python -m PyInstaller --onefile --windowed --name FBX-to-GLB-Converter --add-binary "fbx2gltf.exe:." --add-data "FBX2glTF-LICENSE.txt:." --recursive-copy-metadata pygltflib main.py
```

The executable is written to `dist/FBX-to-GLB-Converter.exe`. The bundled native converter is distributed under the [FBX2glTF license](FBX2glTF-LICENSE.txt).

---

## Notes

* Ensure `fbx2gltf.exe` is accessible; the GUI includes a dependency checker button.
* Converted GLBs are safe to open in Blender, Godot, Three.js, or Unity.

---

## License

MIT License © Torben Van Assche
