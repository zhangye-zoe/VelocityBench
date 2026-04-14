# Single-Cell Velocity Reproduction

This project uses a **shared Conda environment** for reproducing multiple single-cell velocity models, including:

- `scVelo_RE`
- `MultiVelo_RE`
- `MultiVeloVAE_RE`
- `SDEVelo_RE`
- `UniTVelo_RE`
- `VeloVAE_RE`

## Environment Setup

Recommended setup:

- **Python**: 3.10
- **CUDA**: 12.2


Create and activate the environment:

```bash
conda create -n velo python=3.10 -y
conda activate velo
````

Install PyTorch first:

```bash
pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
```

## Core Dependencies

Install the common analysis, visualization, and notebook packages:

```bash
pip install \
  anndata==0.11.4 \
  scanpy==1.11.5 \
  scvelo==0.3.4 \
  cellrank==2.0.7 \
  numpy==1.26.4 \
  scipy==1.15.3 \
  pandas==2.3.3 \
  scikit-learn==1.7.2 \
  matplotlib==3.7.5 \
  seaborn==0.13.2 \
  jupyter==1.1.1
```

## Velocity Models

Install the reproduced velocity frameworks:

```bash
pip install \
  multivelo==0.1.5 \
  multivelovae==0.1.0 \
  unitvelo==0.2.5.2 \
  velovae==0.1.2 \
  sdevelo==0.2.12
```

## Optional Packages

For clustering, graph construction, and visualization, the following packages are also recommended:

```bash
pip install \
  leidenalg==0.11.0 \
  igraph==1.0.0 \
  umap-learn==0.5.11
```

## Additional Notes

Additional package versions can be referenced in `requirements.txt`.

This shared environment is intended for **method reproduction and comparative experiments** under a consistent software stack.
For strict one-to-one reproduction, some models may still require minor adjustments depending on the local CUDA version, GPU driver, or system configuration.
