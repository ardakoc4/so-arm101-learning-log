# Notes

## Week 1 (23–29 Nov 2026) — Environment

### Setup
- OS: Fedora 44, GPU: RTX 5070 Laptop (8 GB, Blackwell sm_120), driver 620.70
- Python 3.12 (uv venv) — LeRobot requires `>=3.12`
- PyTorch from the `cu128` index (Blackwell needs CUDA 12.8+)
- LeRobot from source (`~/robotics/lerobot`): `uv pip install -e ".[training,pusht]"`

### Verification
- [x]`torch.cuda.is_available()` → True
- [x] LeRobot imports (v0.7.1, PushT env OK)

### SO-101 sim environment
- `lerobot/so101-tabletop-mujoco`: exists on HF (also -isaac and -mjwarp variants)
-  Chosen option: lerobot/so101-tabletop-mujoco (no fallback needed)

### Gotchas
- uv's Python downloads are set to manual → `uv python install 3.12` first.
- Large CUDA wheels time out with defaults → `UV_HTTP_TIMEOUT=600`.
