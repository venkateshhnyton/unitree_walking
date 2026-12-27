# Unitree Walking

Reinforcement-learning environment for training a **Unitree G1** humanoid to walk in [NVIDIA Isaac Lab](https://github.com/isaac-sim/IsaacLab), built on Isaac Lab's manager-based RL workflow.

![Rough-surface walking demo](videos/unitree_rough_surface_walking.mp4)

## What's inside

| Path | Description |
| --- | --- |
| `__init__.py` | Registers the Gym environment `Isaac-Custom-unitreeg1-v0` with RSL-RL and rl_games entry points |
| `env_cfg.py` | `unitreeGroundPlaneEnvCfg`: G1 robot configuration, scene, actions, observations, events, rewards, and terminations |
| `terrains.py` | Terrain configuration helpers |
| `mdp/observations.py` | Custom observation terms (base yaw/roll, up/heading projections, feet-to-torso distances) |
| `mdp/rewards.py` | Custom reward and termination terms (posture, feet distance, target progress) |
| `agents/rsl_rl_ppo_cfg.py` | PPO runner configuration for RSL-RL |
| `agents/rl_games_ppo_cfg.yaml` | PPO configuration for rl_games |
| `robot_bringup.py` | Standalone interactive scene script to spawn and inspect the G1 |
| `videos/` | Demo video of rough-surface walking |

## Setup

This folder is an Isaac Lab task package. Copy it into your Isaac Lab installation under:

```
source/extension/isaaclab_tasks/isaaclab_tasks/manager_based/classic/unitree_walking/
```

Isaac Lab will discover the registered environment ID on startup. Requires Isaac Lab / Isaac Sim with `isaaclab_tasks`, `isaaclab_assets`, and either `rsl_rl` or `rl_games` installed.

## Training

```bash
# RSL-RL
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
    --task Isaac-Custom-unitreeg1-v0 --num_envs 4096 --headless

# rl_games
./isaaclab.sh -p scripts/reinforcement_learning/rl_games/train.py \
    --task Isaac-Custom-unitreeg1-v0 --num_envs 4096 --headless
```

## Standalone scene

```bash
./isaaclab.sh -p robot_bringup.py --num_envs 1
```

## License & attribution

Parts of this project are derived from [NVIDIA Isaac Lab](https://github.com/isaac-sim/IsaacLab) and retain their original copyright and `SPDX-License-Identifier: BSD-3-Clause` headers. See [LICENSE](LICENSE) for the BSD-3-Clause terms and upstream attribution.
