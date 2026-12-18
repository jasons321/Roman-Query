# Roman-Query

A label-free β-VAE trained on NASA Roman Space Telescope public images that hunts for gravitational lenses, mergers, and ring galaxies, paired with synthetic anomaly injection validation and a live explorer web app.

## M0 Setup

### 1. Create a Free Roman Research Nexus (MyST) Account

Access to the **Roman Research Nexus** and authenticated MAST queries requires a free **MyST** (STScI Single Sign-On) account:

1. Go to the [Roman Research Nexus Hub](https://roman.science.stsci.edu/hub/) and click **Log In to Nexus** (or follow the MyST registration link if you don't already have an STScI MyST account for HST/JWST).
2. Accept the Terms and Conditions upon first login to provision your cloud JupyterLab workspace.
3. Browse documentation, tutorials, and data models on [Roman Documentation (RDox)](https://roman-docs.stsci.edu/).
4. *(Optional, for authenticated MAST API queries)* Generate a MAST token at <https://auth.mast.stsci.edu/token> and add it to `MAST_API_TOKEN` in `.env`.

### 2. Python Environment Setup (`uv` + Python 3.12)

Install dependencies and create `.venv`:

```bash
uv sync
```

Install optional extras when needed:

```bash
# Development tools (JupyterLab, pytest, ruff) and live explorer app (Streamlit, Plotly)
uv sync --extra dev --extra app

# Roman datamodels (for ASDF/Roman data products)
uv sync --extra roman
```

Copy `.env.example` to `.env` (already created locally during setup; `.env` is gitignored):

```bash
cp .env.example .env
```

### 3. Verify `astroquery` and `mlflow`

```bash
uv run python -c "import sys, astroquery, mlflow, torch, astropy; print('python:', sys.version.split()[0], 'astroquery:', astroquery.__version__, 'mlflow:', mlflow.__version__, 'torch:', torch.__version__, 'mps:', torch.backends.mps.is_available(), 'astropy:', astropy.__version__)"
```

### 4. Local Experiment Tracking (MLflow)

Tracking is configured via `.env` and `configs/tracking.yaml` to store runs locally in `sqlite:///mlflow.db` with artifacts in `./mlartifacts`.

Launch the local MLflow UI:

```bash
uv run mlflow ui --backend-store-uri sqlite:///mlflow.db
```

### 5. Configuration Files (`configs/`)

- `configs/data.yaml`: MAST `roman_wfi` filters (`F106`, `F129`, `F158`, `F184`), raw/processed paths, cutout preprocessing (`size_px: 64`, `asinh` stretch, train/val/test splits), and synthetic anomaly injection settings.
- `configs/model.yaml`: β-VAE architecture (`in_channels: 4`, `latent_dim: 16`, `beta: 4.0`, warmup), training hyperparameters, and anomaly scoring metrics.
- `configs/tracking.yaml`: Local MLflow tracking URI, artifact location, experiment name (`roman-beta-vae`), and run tags.
