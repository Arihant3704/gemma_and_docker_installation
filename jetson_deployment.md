# Deploying a Language Model on a Jetson Edge Device

This guide provides instructions on how to deploy a language model on an NVIDIA Jetson device and interact with it through an API. This allows you to run the model locally on your edge device and access it from other applications.

## 1. Setting up your Jetson Device

Before you begin, ensure your Jetson device is set up correctly:

1.  **Flash the Jetson with the latest JetPack SDK**: The JetPack SDK includes the operating system, CUDA drivers, and other necessary components. You can download it from the [NVIDIA Developer website](https://developer.nvidia.com/embedded/jetpack).

2.  **Ensure you have sufficient storage**: Language models can be large, so make sure you have enough storage space on your Jetson, either on the internal eMMC or an external SSD.

## 2. Installing Docker and the NVIDIA Container Toolkit

To run GPU-accelerated Docker containers, you need to install Docker and the NVIDIA Container Toolkit.

### Step 1: Install Docker

If you don't already have Docker installed, follow the official instructions for your Linux distribution. You can refer to the instructions in the `README.md` file in this directory.

### Step 2: Install the NVIDIA Container Toolkit

The NVIDIA Container Toolkit allows Docker to access the GPU on your Jetson device. This is essential for running models with hardware acceleration.

1.  **Add the NVIDIA container repository**:

    ```bash
    distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
    curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
    curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
    ```

2.  **Install the toolkit**:

    ```bash
    sudo apt-get update
    sudo apt-get install -y nvidia-docker2
    ```

3.  **Restart the Docker daemon**:

    ```bash
    sudo systemctl restart docker
    ```

## 3. Running a Model with an API

There are several ways to run a language model and expose it as an API. One popular option is to use a tool like [text-generation-inference](https://github.com/huggingface/text-generation-inference), which is designed for this purpose. However, for a Jetson device, a more lightweight solution might be preferable.

Here, we'll use a simple example with Ollama, which can also serve models over an API.

### Step 1: Install Ollama

Follow the instructions in the `README.md` file to install Ollama on your Jetson device.

### Step 2: Run the Ollama Server

By default, Ollama runs as a background service. You can check its status with:

```bash
ollama ps
```

If it's not running, you can start it with `ollama serve`.

### Step 3: Pull a Model

Download the model you want to use. For example, to get the Gemma 2B model:

```bash
ollama pull gemma:2b
```

## 4. Using the API

Ollama exposes an API on port `11434` that you can use to interact with the model. You can send requests to this API from your applications.

Here's an example of how to send a request using `curl`:

```bash
curl -X POST http://localhost:11434/api/generate -d '{
  "model": "gemma:2b",
  "prompt": "Why is the sky blue?"
}'
```

This will send a request to the model and stream the response back to you as a series of JSON objects.

### Example in Python

Here's a simple Python script that sends a request to the Ollama API and prints the response:

```python
import requests
import json

def query_model(prompt):
    url = "http://localhost:11434/api/generate"
    data = {
        "model": "gemma:2b",
        "prompt": prompt
    }

    response = requests.post(url, json=data)

    if response.status_code == 200:
        for line in response.iter_lines():
            if line:
                decoded_line = json.loads(line.decode('utf-8'))
                print(decoded_line.get("response", ""), end="", flush=True)
    else:
        print(f"Error: {response.status_code}")

if __name__ == "__main__":
    query_model("Why is the sky blue?")
```

You can run this script on your Jetson device or any other machine on the same network that can access the Jetson's IP address. If you are running it on another machine, replace `localhost` with the Jetson's IP address.

### Example: Connecting from another computer

Let's say your Jetson's IP address is `192.168.1.105`. You would modify the Python script as follows:

```python
import requests
import json

# The IP address of your Jetson device
JETSON_IP = "192.168.1.105"

def query_model(prompt):
    # The URL now points to the Jetson's IP address on the network
    url = f"http://{JETSON_IP}:11434/api/generate"
    
    data = {
        "model": "gemma:2b",
        "prompt": prompt
    }

    print(f"Sending request to {url}...")
    
    try:
        response = requests.post(url, json=data, stream=True)
        response.raise_for_status()  # Raise an exception for bad status codes (4xx or 5xx)

        print("\nModel Response:")
        for line in response.iter_lines():
            if line:
                decoded_line = json.loads(line.decode('utf-8'))
                print(decoded_line.get("response", ""), end="", flush=True)
        print("\n")

    except requests.exceptions.RequestException as e:
        print(f"\nError connecting to the model server: {e}")
        print("Please ensure the Ollama server is running on the Jetson device and that the IP address is correct.")

if __name__ == "__main__":
    # Example prompt
    user_prompt = "What are the main components of a computer?"
    query_model(user_prompt)
```

