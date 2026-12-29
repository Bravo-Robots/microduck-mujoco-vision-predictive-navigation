# MicroDuck Predictive Navigation

[![MicroDuck Predictive Navigation](docs/media/demo.gif)](evidence/seed20.mp4)

Navigate between foam posts using a head-mounted RGB camera. The dashboard compares seven possible paths before the controller chooses a turn.

MicroDuck reached the goal in **11/12 runs** over six layouts and two lighting conditions. The missed run occurred in late lighting.

[Full guide](docs/FULL_GUIDE.md) · [Watch the replay](evidence/seed20.mp4) · [Experiment details](evidence/vision-benchmark.json) · [Español](README.es.md)

## Quickstart

Use Linux, Python 3.12 and [uv](https://docs.astral.sh/uv/). Run these commands from the repository root. Rendering needs OpenGL or EGL.

```bash
uv sync --frozen
./gym.sh --wide --lighting late --seed 20
```

## Tasks

- [Navigation benchmark](docs/FULL_GUIDE.md#navigation-benchmark)
- [Run the gym](docs/FULL_GUIDE.md#run-the-gym)
- [From pixels to a turn command](docs/FULL_GUIDE.md#from-pixels-to-a-turn-command)
- [Separate experiment · Predicting falls after a push](docs/FULL_GUIDE.md#separate-experiment--predicting-falls-after-a-push)
- [Project mirrors](docs/FULL_GUIDE.md#project-mirrors)

## Model and control

The controller updates its obstacle map every 200 ms and predicts the next two seconds of motion. The fall predictor has its own evaluation.

## Evaluation in simulation

| Lighting | Goals reached |
|---|---:|
| Day | 6/6 |
| Late | 5/6 |

## Project structure

| Area | File |
|---|---|
| Source | [`duckworld/vision_benchmark.py`](duckworld/vision_benchmark.py) |
| Run | [`gym.sh`](gym.sh) |
| Run | [`tools/export_model.py`](tools/export_model.py) |
| Tests | [`tests/test_release.py`](tests/test_release.py) |
| Documentation | [`README.es.md`](README.es.md) |

## Tests

```bash
.venv/bin/python -m unittest discover -s tests -q
```

## Related projects

[Microduck RL by Pollen Robotics](https://github.com/pollen-robotics/microduck_rl)

## License and credits

[LICENSE](LICENSE) · [THIRD_PARTY.md](THIRD_PARTY.md)
