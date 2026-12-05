
# SO-ARM101 Learning Log

My learning log for robot learning (imitation learning for robot arms)
with the SO-ARM101 arm, Hugging Face LeRobot and ROS 2.

**Goal:** build 2 portfolio projects by April 2027. Start in simulation,
then move to a real SO-ARM101 arm.

## Progress

| Week | Topic | Result |
|------|-------|--------|
| 1 | Environment setup | LeRobot 0.7.1 + PyTorch (CUDA 12.8) running on Fedora with an RTX 5070 |
| 2 | Datasets & pretrained policies | Inspected the PushT dataset. Pretrained Diffusion Policy reached **66% success** (33/50) |

Detailed notes, setup issues and their fixes are in [NOTES.md](NOTES.md).

## Next steps
- Train my own Diffusion Policy on PushT and compare it with the pretrained model
- Control the SO-101 arm in a MuJoCo simulation
- Record demos in sim and train an ACT policy

## Stack
Python 3.12 · PyTorch · LeRobot · MuJoCo · (ROS 2, coming later)
