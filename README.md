# Llama.cpp Server Docker Setup

This Docker Compose setup allows you to easily run any quantized GGUF model using the official llama.cpp server.

## Prerequisites

- Docker and Docker Compose installed
- A quantized GGUF model file

## Setup

1. Place your quantized model file (*.gguf) in the `./models` directory
2. Update the model path in `docker-compose.yml` if needed
3. Adjust the configuration parameters as necessary

## Quick Start

```bash
# Start the server
docker-compose up -d

# Check if the server is running
curl http://localhost:8080/health

# Make a test request
curl -X POST http://localhost:8080/completion \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Hello, how are you?",
    "temperature": 0.7,
    "top_p": 0.9,
    "max_tokens": 100
  }'
```

## Configuration

The `docker-compose.yml` file includes the following key settings:

- **Model Path**: `./models/model.gguf` (update this to match your model filename)
- **Context Size**: 4096 tokens
- **Threads**: 4 (adjust based on your CPU cores)
- **GPU Layers**: 33 (adjust based on your GPU memory)

## Customization

Modify the `command` section in `docker-compose.yml` to adjust server parameters:

```yaml
command: >
  --model /models/your-model.gguf
  --host 0.0.0.0
  --port 8080
  --ctx-size 4096
  --threads 8
  --cpu-threads-batch 8
  --batch-size 512
  --ubatch-size 512
  --n-gpu-layers 60
```

## Supported Models

This setup works with any GGUF format quantized model from:
- Hugging Face (search for `.gguf`)
- TheBloke repositories
- Other GGUF-compatible sources

## API Endpoints

Once running, the server provides:
- `/completion` - Text completion
- `/chat/completion` - Chat completion (OpenAI compatible)
- `/health` - Health check
- `/models` - Model information