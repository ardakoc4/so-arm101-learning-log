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

## Week 2 (30 Nov – 6 Dec 2026) — Data

### PushT dataset
- Observation: image + state (2D agent position)
- Action: 2D target position
- Episode 0: 161 frames (~16.1 s at 10 fps), success: yes
- Episode 5: 157 frames (~15.7 s), success: yes
- Difference I noticed: Episode 5 is slightly shorter (4 frames ≈ 0.4 s).
  The gap is small. Human demos vary naturally, which is why a policy
  learns from many episodes instead of just one.

### Pretrained policy eval
- `lerobot/diffusion_pusht`: 66% success (33/50 episodes, 95% CI 52–78%)
- Needed: `uv pip install -e ".[diffusion]"`
