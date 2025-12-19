# CryptoHack + AI Docker Container

A Jupyter Notebook environment for **crypto CTF / CryptoHack-style work** *plus* a separate **AI/ML Python environment** for dataset evaluation and lightweight model training.

This repo started from the CryptoHack Docker idea (Sage + pwntools + PyCryptodome + z3) and adds an isolated **“Python (AI)”** Jupyter kernel with scikit-learn + PyTorch (CPU) and common data tooling.

> **macOS / Apple Silicon (arm64) note:** this image is built to run **natively on arm64** using `sagemathinc/sagemath-arm64`.

Feel free to make modification for your OS architecture.

---

## What’s included

### Crypto / CTF stack (Sage environment)
- SageMath (10.x)
- `pwntools`
- `pycryptodome`
- `z3-solver`

### AI / ML stack (separate venv + kernel)
Installed into an isolated virtualenv (so it won’t conflict with Sage’s Python), and exposed in Jupyter as:

- **Kernel:** `Python (AI)`

Packages are defined in `requirements-ai.txt` (edit this file to customize your AI environment). Typical inclusions:
- `numpy`, `scipy`, `pandas`, `scikit-learn`
- `torch` (CPU)
- plus optional tooling like `datasets`, `transformers`, `pyarrow`, `polars`, `tensorboard`, etc.

---

BUILD:

From the repo directory (where the `Dockerfile` lives):

```bash
docker build -t cryptohack-ai:arm64 .

mkdir -p datasets

THEN:

docker run --rm -it \
  --name cryptohack-ai \
  -p 127.0.0.1:8888:8888 \
  --cpus="4" \
  --memory="4g" \
  --shm-size="2g" \
  -v "$PWD/work":/home/user/work \
  cryptohack-ai:arm64

4 CPU Cores and 4GB RAM is plenty for lightweight AI

NAVIGATE: http://127.0.0.1:8888