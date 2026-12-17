# Data Mining Hackathon

Compression of 512-dim document vectors into 16 real numbers (task A) and 64 bits (task B), preserving cosines and angles between documents.

## Setup

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Put the competition files in `data/`:

- `data/reference_vectors.npz`
- `data/sample_submission.csv`

Then run `hackathon.ipynb`.
