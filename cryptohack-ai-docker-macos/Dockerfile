FROM sagemathinc/sagemath-arm64:10.5

USER root
ENV DEBIAN_FRONTEND=noninteractive

# Base utilities + deps commonly needed by ML/data wheels
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        tmux \
        vim \
        netcat-openbsd \
        python3-venv \
        python3-pip \
        build-essential \
        git \
        curl \
        ca-certificates \
        libgomp1 \
        libjpeg-dev \
        libpng-dev \
    ; \
    rm -rf /var/lib/apt/lists/*

# sagemathinc/sagemath-arm64 uses a non-root user named "user" (home: /home/user)
USER user
WORKDIR /home/user

# CryptoHack tooling inside Sage's environment
RUN sage -pip install \
    pwntools \
    pycryptodome \
    z3-solver

# -----------------------------
# AI / ML additions in isolated venv (keeps Sage clean)
# -----------------------------
ARG AI_VENV=/home/user/ai-venv
# On Apple Silicon + Docker Desktop you won't have NVIDIA GPU passthrough,
# so CPU is the right default.
ARG TORCH_INDEX_URL=https://download.pytorch.org/whl/cpu

COPY --chown=user:user requirements-ai.txt /tmp/requirements-ai.txt
RUN set -eux; \
    python3 -m venv "${AI_VENV}"; \
    "${AI_VENV}/bin/pip" install --no-cache-dir -U pip setuptools wheel; \
    "${AI_VENV}/bin/pip" install --no-cache-dir -r /tmp/requirements-ai.txt; \
    # Keep this minimal for arm64 reliability; add torchvision/torchaudio later if you need them
    "${AI_VENV}/bin/pip" install --no-cache-dir torch --index-url "${TORCH_INDEX_URL}"; \
    # Register an AI kernel in the user's Jupyter kernels dir
    "${AI_VENV}/bin/python" -m ipykernel install --user \
        --name ai \
        --display-name "Python (AI)"

# Notebooks + UI tweaks
COPY --chown=user:user cryptohack_example.ipynb .
COPY --chown=user:user z3_example.ipynb .

RUN mkdir -p /home/user/.sage/jupyter-4.1/custom

ENV PWNLIB_NOTERM=true

ENV BLUE='\033[0;34m'
ENV YELLOW='\033[1;33m'
ENV RED='\e[91m'
ENV NOCOLOR='\033[0m'

ENV BANNER=" \n\
${BLUE}----------------------------------${NOCOLOR} \n\
${YELLOW}CryptoHack + AI Docker Container${NOCOLOR} \n\
\n\
${RED}After Jupyter starts, visit http://127.0.0.1:8888${NOCOLOR} \n\
${BLUE}----------------------------------${NOCOLOR} \n\
"

CMD ["sh", "-lc", "printf '%b' \"$BANNER\" && exec sage -n jupyter --NotebookApp.token='' --no-browser --ip='0.0.0.0' --port=8888"]