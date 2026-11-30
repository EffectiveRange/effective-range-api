# Use the base image that devcontainer.json specifies
FROM node:26-trixie
ENV NG_FORCE_TTY=false

# Install release tooling
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends git gh jq \
    && rm -rf /var/lib/apt/lists/*

# Set the working directory inside the container
WORKDIR /workspaces/effective-range-api
