# acemusic.cpp — Windows builds

Unofficial Windows builds of [acemusic.cpp](https://github.com/ServeurpersoCom/acemusic.cpp),
the local ACE Music V1 Flash song-generation server: caption + lyrics in, a 48 kHz
stereo song out, plus the plan and the ABC score the model wrote on the way.
Covers come from a recording through the SheetSage2 transcriber on MERT-v2.

**This repository ships no source code and no model weights.** It exists so the
binaries can be downloaded and updated without building them by hand. Every
build is compiled from upstream at the commit named in its release notes.

## What's in a release

| Asset | Backend | Size | Notes |
|---|---|---|---|
| `acemusic.cpp-windows-x64-vulkan-cpu.zip` | Vulkan + CPU | ~16 MB | Runs on any GPU vendor (and CPU); no NVIDIA runtime needed |
| `acemusic.cpp-windows-x64-cuda13.zip` | CUDA 13 + CPU | ~558 MB | Fastest on NVIDIA; needs an R580+ driver. The CUDA runtime is inside (`cublasLt64_13.dll` alone is 476 MB) |

Each zip unpacks flat into one folder:

```
am-server.exe  am-synth.exe  am-transcribe.exe
mp3-codec.exe  quantize.exe  test-*.exe
ggml.dll  ggml-base.dll  ggml-cpu.dll  ggml-vulkan.dll   (or ggml-cuda.dll + cublas/cudart)
msvcp140.dll  msvcp140_1.dll  vcruntime140.dll  vcruntime140_1.dll  vcomp140.dll
runtime.json  LICENSE  ACE-Music-V1-Flash.LICENSE
```

The MSVC runtime DLLs are bundled so the engine runs on a machine without the
Visual C++ redistributable. `runtime.json` records the upstream commit, the
ggml commit and the backend this build was compiled with.

`SHA256SUMS` covers every asset — check it before running anything:

```powershell
Get-FileHash .\acemusic.cpp-windows-x64-cuda13.zip -Algorithm SHA256
```

## How to use it

The server needs model files that are **not** here (about 6 GB for the Q8_0 set):

- `ACE-Music-V1-Flash-lm-Q8_0.gguf` (2.09 GB) — language model
- `ACE-Music-V1-Flash-dit-Q8_0.gguf` (3.20 GB) — DiT
- `ACE-Music-V1-Flash-decoder-F32.gguf` (724 MB) — audio decoder (F32 only)
- optional transcriber for covers: `SheetSage2-Q8_0.gguf` + `MERT-v2-FullSong-Q8_0.gguf`
  (keep them beside each other, same quant)

Get the GGUFs from [Serveurperso/ACE-Music-V1-Flash-GGUF](https://huggingface.co/Serveurperso/ACE-Music-V1-Flash-GGUF),
from `catterda/ACE-Music-V1-Flash-GGUF` on ModelScope, or convert the official
checkpoints (`acemusic/ACE-Music-V1-Flash` on ModelScope or
[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
on Hugging Face) with acemusic.cpp's `convert.py` and `quantize`.

```powershell
.\am-server.exe --host 127.0.0.1 --port 8087 `
  --lm models\ACE-Music-V1-Flash-lm-Q8_0.gguf `
  --dit models\ACE-Music-V1-Flash-dit-Q8_0.gguf `
  --decoder models\ACE-Music-V1-Flash-decoder-F32.gguf `
  --transcriber models\SheetSage2-Q8_0.gguf
```

Then open <http://localhost:8087>.

Useful flags: `--device CUDA0|Vulkan0|CPU`, `--low-vram`, `--vae-chunk N`,
`--vae-overlap N`, `--max-batch N`, `--transcriber <gguf>`. Full list:
`am-server.exe --help`. `am-synth.exe` runs one request JSON without the
server, `am-transcribe.exe` runs the transcriber alone, `quantize.exe
<input.gguf> <output.gguf> <type>` requantizes.

## How these builds are made

```powershell
git clone https://github.com/ServeurpersoCom/acemusic.cpp
cd acemusic.cpp

# Vulkan + CPU
cmake -B build -G "Ninja Multi-Config" -DGGML_VULKAN=ON -DGGML_CUDA=OFF
cmake --build build --config Release -j

# CUDA + CPU (CUDA 13)
cmake -B build-cuda -G "Ninja Multi-Config" -DGGML_CUDA=ON -DGGML_VULKAN=OFF `
  -DCUDAToolkit_ROOT="<cuda>" -DCMAKE_CUDA_COMPILER="<cuda>/bin/nvcc.exe"
cmake --build build-cuda --config Release -j
```

MSVC (Visual Studio Build Tools 2022) + CMake + Ninja. The CUDA package uses
CMakeLists' default architectures: sm_75 / sm_80 PTX, sm_86 / sm_89 SASS,
sm_120a / sm_121a SASS. The DLLs beside the executable are copied from the
compiler's redistributable folder and the CUDA toolkit's `bin\x64`.

## Licence

acemusic.cpp is MIT-licensed (© the acemusic.cpp authors) — see [LICENSE](LICENSE).
The build includes ggml (MIT) and, in the CUDA package, NVIDIA CUDA runtime
libraries, which NVIDIA permits redistributing as part of an application.

The **model weights are not included** and are not MIT. ACE Music V1 Flash
weights are under the [ACE Music v1 Flash Community License
Agreement](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE):
commercial use is allowed under USD 500,000 annual revenue, and products using
the model must show "ACE Music" linked to <https://acemusic.ai>. The optional
SheetSage2 / MERT-v2-FullSong transcriber files are CC BY-NC 4.0 —
non-commercial only.

This is not an official release of acemusic.cpp and is not endorsed by its
authors. If a build is broken or a licence holder objects, open an issue — it
will be pulled.
