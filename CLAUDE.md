# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RKLLM SDK for deploying large language models on Rockchip NPU platforms (RK3588, RK3576, RK3562, RV1126B). The SDK has two main components:

- **rkllm-toolkit** (PC-side): Python package for converting HuggingFace/GGUF models to `.rkllm` format with quantization. Distributed as pre-built `.whl` files in `rkllm-toolkit/packages/`.
- **rkllm-runtime** (device-side): C/C++ library (`librkllmrt.so`) providing the RKLLM C API for on-device inference. Pre-built binaries for Linux (aarch64/armhf) and Android (arm64-v8a/armeabi-v7a) in `rkllm-runtime/`.

## Architecture

The workflow is: HuggingFace model → `rkllm-toolkit` (convert + quantize on PC) → `.rkllm` file → `rkllm-runtime` (inference on Rockchip device).

**C API** (`rkllm-runtime/Linux/librkllm_api/include/rkllm.h`): Core functions are `rkllm_init`, `rkllm_run`/`rkllm_run_async`, `rkllm_destroy`. Results delivered via `LLMResultCallback`. Supports text prompt, token, embedding, and multimodal input types.

**Multimodal models** use a two-stage pipeline: vision encoder runs on RKNN (`librknnrt.so` via rknn-toolkit2), then image embeddings feed into the RKLLM language model. The vision+projector component is exported separately as `.rknn` via ONNX.

## Examples

Three example projects under `examples/`:

1. **rkllm_api_demo** — Basic text LLM inference. Export with `export/export_rkllm.py`, deploy C++ demo from `deploy/`.
2. **multimodal_model_demo** — Vision-language models (Qwen2-VL, InternVL, etc.). Export vision (`export/export_vision*.py`) and LLM separately, deploy combined C++ demo.
3. **rkllm_server_demo** — Flask/Gradio server wrapping the C API, OpenAI-compatible format.

## Build Commands

C++ demos use CMake with aarch64 cross-compilation. The build scripts expect a GCC cross-compiler at `~/opts/gcc-arm-10.2-2020.11-x86_64-aarch64-none-linux-gnu/` by default (editable in scripts).

```bash
# Build text LLM demo (Linux aarch64)
cd examples/rkllm_api_demo/deploy
./build-linux.sh          # or ./build-android.sh

# Build multimodal demo (Linux aarch64)
cd examples/multimodal_model_demo/deploy
./build-linux.sh          # or ./build-android.sh

# Build server demo
cd examples/rkllm_server_demo
./build_rkllm_server_flask.sh --workshop /path --model_path /path/model.rkllm --platform rk3588
```

Output goes to `deploy/install/demo_Linux_aarch64/` with executables and `lib/` directory.

## Model Conversion (Python)

```bash
# Install toolkit (Python 3.9-3.12, x86_64 Linux only)
pip install rkllm-toolkit/packages/rkllm_toolkit-1.2.3-cp310-cp310-linux_x86_64.whl

# Generate quantization calibration data, then export
cd examples/rkllm_api_demo/export
python generate_data_quant.py -m /path/to/model
python export_rkllm.py

# For RWKV7 models: Python 3.12 required, use requirements_rwkv7.txt
export BUILD_CUDA_EXT=0  # needed for Python 3.12
```

Quantization types: `w8a8`/`w8a8_gx` (use `normal` algorithm), `w4a16`/`w4a16_gx` (use `grq` algorithm). Set `optimization_level=0` for best runtime performance in benchmarks.

## Device Deployment

```bash
adb push install/demo_Linux_aarch64 /data
adb shell
cd /data/demo_Linux_aarch64
export LD_LIBRARY_PATH=./lib
export RKLLM_LOG_LEVEL=1          # enables performance logging
./llm_demo /path/to/model.rkllm 2048 4096   # max_new_tokens max_context_len
```

Performance scripts in `scripts/`: `fix_freq_rk3588.sh` (and variants per platform) for fixed-frequency testing, `eval_perf_watch_cpu.sh` and `eval_perf_watch_npu.sh` for utilization monitoring.

## Key Constraints

- The toolkit `.whl` packages are x86_64 Linux only; the runtime `.so` files are aarch64/armhf only — no native compilation on either side.
- For multimodal demos, `max_context_len` must be greater than `text_tokens + image_tokens + max_new_tokens`.
- Multimodal model image tokens (`img_start`, `img_end`, `img_content`) are model-specific — check each model's config or `modeling_*.py`.
- If `libomp.so` is missing on device, copy it from the cross-compilation toolchain to the same directory as `librkllmrt.so`.
