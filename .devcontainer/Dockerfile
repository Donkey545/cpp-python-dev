# =============================================================================
# Multistage Development Container Dockerfile
# =============================================================================
#
# Purpose: Optimized dev container with ROCm, Python, and full Ubuntu toolset
# Base Image: rocm-base-python (custom ROCm-aware image)
# Maintainer: Dominic Lopriore
#
# Build Arguments:
#   - DEV_IMAGE: Base image tag (default: rocm-base-python:1)
#   - REMOTE_UID: Development user UID
#   - REMOTE_GID: Development user GID
#   - REMOTE_GN: Development group name
#   - USERNAME: Development username
#
# Stages:
#   1. system-base: Install all Ubuntu and ROCm system packages
#   2. python-env: Build isolated Python venv
#   3. final: Configure user and assemble runtime image
#
# =============================================================================

# =============================================================================
# Stage 1: System Base - Install all system-level dependencies
# =============================================================================
ARG DEV_IMAGE
FROM ${DEV_IMAGE} AS system-base

# Prevent interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Install core system management tools first
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    software-properties-common \
    apt-transport-https \
    gnupg2 \
    && rm -rf /var/lib/apt/lists/*

# Restore full Ubuntu environment (unminimize) and install standard tools
RUN yes | unminimize && \
    apt-get update && apt-get install -y --no-install-recommends \
    # --- Standard Ubuntu Essentials ---
    sudo \
    locales \
    man-db \
    manpages-dev \
    bash-completion \
    # --- File & Text Utilities ---
    vim \
    nano \
    less \
    grep \
    sed \
    gawk \
    ripgrep \
    fd-find \
    tree \
    file \
    rsync \
    # --- Networking & SSH ---
    curl \
    wget \
    openssh-client \
    iputils-ping \
    iproute2 \
    net-tools \
    dnsutils \
    traceroute \
    # --- Process & System Monitoring ---
    procps \
    htop \
    lsof \
    strace \
    gdb \
    valgrind \
    # --- Development Toolchain ---
    build-essential \
    gcc \
    g++ \
    make \
    cmake \
    pkg-config \
    autoconf \
    automake \
    libtool \
    git \
    git-lfs \
    # --- Python Development ---
    python3-dev \
    python3-venv \
    python3-pip \
    libffi-dev \
    libssl-dev \
    zlib1g-dev \
    # --- ROCm/GPU Development (adjust for your base image) ---
    rocm-dev \
    rocm-libs \
    miopen-hip \
    rocblas \
    rocfft \
    rocrand \
    && rm -rf /var/lib/apt/lists/*

# Configure locales (common dev environment requirement)
RUN locale-gen en_US.UTF-8 && update-locale LANG=en_US.UTF-8
ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

# =============================================================================
# Stage 2: Python Environment - Create isolated venv with dependencies
# =============================================================================
FROM system-base AS python-env

# Copy requirements early for better layer caching
COPY .devcontainer/dev-requirements.txt /tmp/dev-requirements.txt

# Create virtual environment and install Python packages
RUN python3 -m venv /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir --upgrade \
        pip setuptools wheel && \
    /opt/venv/bin/pip install --no-cache-dir -r /tmp/dev-requirements.txt && \
    # Cleanup
    rm /tmp/dev-requirements.txt

# =============================================================================
# Stage 3: Final - Configure non-root user and environment
# =============================================================================
ARG DEV_IMAGE
FROM system-base AS final

# Copy prepared Python environment from stage 2
COPY --from=python-env /opt/venv /opt/venv

# Build arguments for user configuration (redeclare for this stage)
ARG REMOTE_UID=1000
ARG REMOTE_GID=1000
ARG REMOTE_GN=developers
ARG USERNAME=devuser

# Configure non-root user with passwordless sudo and GPU access
RUN set -eux; \
    # Create or ensure group exists with correct GID
    if ! getent group "${REMOTE_GID}" >/dev/null 2>&1; then \
        groupadd -g "${REMOTE_GID}" "${REMOTE_GN}"; \
    elif [ "$(getent group "${REMOTE_GID}" | cut -d: -f1)" != "${REMOTE_GN}" ]; then \
        groupmod -n "${REMOTE_GN}" "$(getent group "${REMOTE_GID}" | cut -d: -f1)" || true; \
    fi; \
    # Create or ensure user exists with correct UID/GID
    if ! getent passwd "${USERNAME}" >/dev/null 2>&1; then \
        if getent passwd "${REMOTE_UID}" >/dev/null 2>&1; then \
            EXISTING_USER="$(getent passwd "${REMOTE_UID}" | cut -d: -f1)"; \
            usermod -l "${USERNAME}" -d "/home/${USERNAME}" -m "${EXISTING_USER}"; \
        else \
            useradd -m -d "/home/${USERNAME}" -s /bin/bash -u "${REMOTE_UID}" -g "${REMOTE_GID}" "${USERNAME}"; \
        fi; \
    else \
        usermod -u "${REMOTE_UID}" -g "${REMOTE_GID}" "${USERNAME}"; \
    fi; \
    # Configure home directory ownership
    mkdir -p "/home/${USERNAME}"; \
    chown -R "${REMOTE_UID}:${REMOTE_GID}" "/home/${USERNAME}"; \
    # Configure passwordless sudo
    echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > "/etc/sudoers.d/${USERNAME}"; \
    chmod 0440 "/etc/sudoers.d/${USERNAME}"; \
    # Add user to GPU access groups
    usermod -aG video,render "${USERNAME}" || true

# Set development environment variables
ENV HOME="/home/${USERNAME}" \
    BUILD_USER="${USERNAME}" \
    PATH="/opt/venv/bin:${PATH}" \
    PYTHONPATH="/workspaces:${PYTHONPATH}" \
    ROCM_PATH="/opt/rocm"

# Set working directory to workspace mount point
WORKDIR /workspaces

# Default to bash shell for interactive development
CMD ["/bin/bash"]