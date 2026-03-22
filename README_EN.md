# Web VRM Poser

[日本語版 (Japanese)](README.md)

**🌐 [Try it here directly in your browser! (Demo)](https://k3peta.github.io/web-vrm-poser/)**


A purely browser-based, serverless tool for developers and creators to visually edit VRM poses and convert between `.vroidpose` and Three.js (Euler XYZ) JSON format.

With this tool, you can apply poses to your VRM models, easily export the pose data for game or web development code, or download the result back as a `.vroidpose` file for reuse across different VRoid models.

## Features
* **100% Client-Side**: No server required. Just drag and drop your files into the browser.
* **Granular GUI Controls**: Real-time slider adjustments for all humanoid bones (head, arms, fingers, body, and legs) using `lil-gui`.
* **One-Click Presets**: Built-in common pose presets including "Hands Up" and "Stand", as well as highly optimized hand presets for "Fist", "Peace", and "Point".
* **Two-Way Format Conversion (Export & Download)**:
  * **Code Export**: Automatically generates and copies the pose in Three.js JSON (Euler) format—ready to be pasted directly into applications like AITuber or VRM projects.
  * **.vroidpose Download**: Transforms your custom pose back into a `.vroidpose` file (using Unity's Quaternion left-handed orientation), allowing you to save and apply the pose to other VRM characters via VRoid Studio.

## Usage
1. Open `index.html` in your web browser (or visit the hosted GitHub Pages URL).
2. Drag & Drop a `.vrm` model onto the screen.
3. (Optional) Drop an existing `.vroidpose` file, or select a base pose from the "Presets" panel on the right.
4. Fine-tune your pose using the sliders.
5. Click **"📋 Copy Code"** to copy the programmatic code for your application.
6. Click **"💾 Save as .vroidpose"** to download the VRoid-compatible pose file for reuse.

## License
MIT License
