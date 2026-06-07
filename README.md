# Inference Server

High-throughput model inference server in C++.

## Features
- Dynamic batching
- Streaming responses (SSE)
- CUDA & ROCm backends
- Model warm-up
- Prometheus metrics

## Build
```bash
mkdir build && cd build
cmake .. -DUSE_ROCM=ON
make -j$(nproc)
./inference_server --model model.onnx --port 8080
```
