# Yutani-GPUInfo v1.1
A lightweight, single-file, framework-independent Delphi unit for universal Windows hardware-based GPU capability, VRAM, OpenGL 4.3 Compute/SSBO, and Vulkan API detection — with **zero external dependencies** (works standalone in VCL, FireMonkey, Console, or Service apps; the included VCL demo is just a minimal 1-button `TMemo` wrapper around `DetectGPUCapabilities` and `FormatGPUReport`).      
    
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/LaMitaOne/Yutani-GPUInfo)    
          
<img height="400" alt="Unbenannt" src="https://github.com/user-attachments/assets/b5c39a5a-5960-40ca-82e5-c977b130a81f" />
    
Instead of relying on fragile GPU name blacklists or whitelists, it queries actual hardware limits, memory availability, and real-world compute shader throughput across NVIDIA, AMD, Intel (HD / Iris / Arc), and exotic or virtualized GPUs.    
     
## Features
- **Single-file drop-in unit:** Just add `Yutani.GPUInfo.pas` to your `uses` clause—no third-party libraries, headers, or DLL wrappers required.
- **Vendor-agnostic VRAM detection:** Combines Windows DXGI (`dxgi.dll`) adapter enumeration (`DedicatedVideoMemory` & `SharedSystemMemory`) with OpenGL extensions (`GL_NVX_gpu_memory_info` & `GL_ATI_meminfo`).     
- **OpenGL 4.3+ feature & limit queries:** Checks Compute Shaders, SSBOs, `imageLoad`/`imageStore`, Bindless Textures, max workgroup counts, and max SSBO sizes.
- **15ms live compute micro-benchmark:** Runs a quick 262K-element SSBO compute pass to measure real GPU memory bandwidth and ALU throughput (`ComputeScore`).
- **Automatic hardware tiering:** Classifies the GPU into `gtFallback`, `gtLowIGPU`, `gtMidIGPU`, or `gtDedicatedGPU` and provides ready-to-use workload budgets.
- **Dynamic Vulkan API Detection (`vulkan-1.dll`):** Probes Vulkan availability, driver/API version (`Major.Minor.Patch`), and active physical device name dynamically at runtime with zero external Vulkan SDKs or static DLL dependencies.   
    
   
## Quick Usage
*(Requires an active OpenGL context)*
     
```pascal
uses
  Yutani.GPUInfo;

var
  Caps: TGPUCapabilities;
begin
  Caps := DetectGPUCapabilities(True); // True = include ~15ms live compute benchmark
  Memo1.Lines.Text := FormatGPUReport(Caps);
end;
```
      
## Example Output (Ryzen 4500U / Vega 6 iGPU)
     
```text
=== Yutani Universal GPU Report ===
Vendor:          ATI Technologies Inc.
Renderer:        AMD Radeon(TM) Graphics
OpenGL / GLSL:   4.6.0 Compatibility Profile Context (v4.6) | 4.60
-----------------------------------
Compute Shader:  YES
SSBO Support:    YES
ImageLoadStore:  YES
Bindless Tex:    YES
-----------------------------------
Dedicated VRAM:  495 MB (Dedicated Hardware: NO)
Shared Sys-RAM:  3600 MB
Free VRAM (GL):  495 MB
WorkGroups Max:  2147483647 x 65535 x 65535
Max SSBO Size:   2047 MB
15ms GPU Bench:  3.34 ms (Compute Score: 299)
-----------------------------------
Detected Tier:   Modern iGPU / UMA (Balanced)
Auto-Budget:     1500000 Particles | 500000 Grass Blades
===================================
```    
     
## Included in this Repository    
- `Yutani.GPUInfo.pas` — Standalone detection unit     
- VCL sample project + precompiled `.exe` to test your GPU right away     
       
Part of Yutani https://github.com/LaMitaOne/Yutani-Building-better-worlds    
