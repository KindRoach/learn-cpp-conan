FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    ninja-build \
    git \
    python3 \
    python3-pip \
    clangd \
    && rm -rf /var/lib/apt/lists/*

# Install Conan 2.x
RUN pip3 install --break-system-packages conan

# Create the default Conan profile so lessons work immediately without extra setup
RUN conan profile detect --force
