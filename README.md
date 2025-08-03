# Gemma and Docker Installation Guide

This guide provides instructions on how to install Docker on a Linux system, how to run Gemma models locally, and how to obtain an API key for using language models on an edge device.

## 1. How to Install Docker in Linux (Ubuntu/Debian)

Docker is a platform for developing, shipping, and running applications in containers. Here's how to install it on a Debian-based Linux distribution like Ubuntu:

### Step 1: Update your system

First, update your package list and install some prerequisite packages which allow `apt` to use a repository over HTTPS:

```bash
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

### Step 2: Add Docker’s official GPG key

Next, add Docker’s official GPG key to ensure the authenticity of the Docker packages:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### Step 3: Set up the stable repository

Now, set up the stable Docker repository so you can install the latest version of Docker:

```bash
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 4: Install Docker Engine

Finally, update your package list again and install Docker Engine:

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

### Step 5: Verify the installation

You can verify that Docker has been installed correctly by running the "hello-world" image:

```bash
sudo docker run hello-world
```

This command downloads a test image and runs it in a container. If the installation was successful, it will print a confirmation message.

## 2. How to Install and Run a Gemma Model

Gemma is a family of lightweight, state-of-the-art open models from Google. You can run these models locally on your machine using a tool like Ollama.

*Note: As of my last update, the available Gemma models are typically 2B and 7B parameters. There isn't an official 3B or 4B model, so this guide will focus on the available sizes.*

### Step 1: Install Ollama

Ollama is a tool that allows you to run large language models locally. You can install it with a single command:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Step 2: Run a Gemma model

Once Ollama is installed, you can download and run a Gemma model. For example, to run the Gemma 2B model, use the following command:

```bash
ollama run gemma:2b
```

To run the 7B model, you would use:

```bash
ollama run gemma:7b
```

This will start an interactive session where you can chat with the model.

## 3. How to Fetch an API Key for an Edge Device

To use a large language model on an edge device, you typically need an API key from a cloud service that hosts the model. This allows your device to send requests to the model and receive responses. Here's a general guide on how to get an API key, using Google AI Platform as an example for Gemma models.

### Step 1: Create a Google Cloud Platform (GCP) Account

If you don't already have one, you'll need to create a GCP account and set up a project.

1.  Go to the [Google Cloud Console](https://console.cloud.google.com/).
2.  Create a new project.
3.  Enable billing for the project. Many services have a free tier, but a billing account is often required.

### Step 2: Enable the necessary APIs

For using Gemma models, you'll likely need to enable the "Vertex AI" API or a similar service.

1.  In the Google Cloud Console, navigate to the "APIs & Services" dashboard.
2.  Click on "+ ENABLE APIS AND SERVICES".
3.  Search for "Vertex AI" and enable it for your project.

### Step 3: Create an API Key

1.  In the "APIs & Services" dashboard, go to the "Credentials" page.
2.  Click on "+ CREATE CREDENTIALS" and select "API key".
3.  An API key will be created for you. It's a long string of characters.

### Step 4: Secure your API Key

It is crucial to keep your API key secure.

*   **Do not embed it directly in your code**, especially if the code will be publicly visible.
*   Use environment variables or a secrets management service to store and access your API key.
*   Restrict the API key to be used only from specific IP addresses or for specific APIs to limit its potential misuse.

Once you have your API key, you can use it in your edge device's application to make requests to the Gemma model's API endpoint. The specific implementation will depend on the programming language and the libraries you are using.
