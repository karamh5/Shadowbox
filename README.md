# SHADOWBOX

**Box a video game with your body. The opponent is a reinforcement-learning agent small enough to run on a Raspberry Pi.**

![SHADOWBOX demo: webcam with detected punch on the left, the Unity game on the right](assets/demo.gif)

SHADOWBOX turns a webcam into a boxing controller. You shadowbox in front of a camera, a pose model reads your body, a tiny neural network classifies each punch, and your fighter throws it in a Unity 3D boxing game. The fighter across the ring is controlled by a PPO policy that was trained with reinforcement learning, distilled to a 24-64-64-16 network, and quantized to INT8 (10.6 KB). It runs on a Raspberry Pi 4, with an out-of-distribution monitor that hands control to a scripted guard when the human plays in a way the policy never saw.

## Why this project

Deploying a learned controller on a small device raises three problems at once: it has to be small, fast and safe. SHADOWBOX is a complete loop that exercises all three on real hardware, with a human in it:

1. **Perception.** Webcam, MediaPipe pose, and a 1D-CNN punch classifier (7 classes) quantized to an 8.8 KB INT8 model.
2. **Decision.** A PPO policy trained in Unity ML-Agents, distilled and quantized, deciding 10 times per second.
3. **Safety.** A Mahalanobis-distance monitor that detects out-of-distribution play and falls back to a scripted opponent.

## Headline results

All measurements are on real hardware: a Windows laptop with a discrete GPU, a Raspberry Pi 4 Model B (8 GB), an Anker PowerConf C200 camera. Full tables, methods and caveats are in [`docs/results.md`](docs/results.md).

**The opponent (reinforcement learning).** 60 rounds per scripted opponent. Two opponents (`turtle`, `flurry`) were never seen in training.

| model | size | random | advance | retreat | turtle (held out) | flurry (held out) |
|---|---|---|---|---|---|---|
| Run 1 PPO teacher | 93.1 KB | 0.00 | 1.00 | 0.00 | 0.00 | 1.00 |
| Run 2 PPO teacher | 93.1 KB | 0.92 | 1.00 | 1.00 | 0.98 | 1.00 |
| **Run 2 distilled, INT8** | **10.6 KB** | **0.97** | **1.00** | **1.00** | **1.00** | **1.00** |

- **A reward-design failure, found and fixed.** Run 1 beat only the two bots that walk into range. Instrumenting a round showed the agent never moved forward: it stood 2.40 m away with a 1.45 m reach and threw hooks at empty air. The time cost was so small (-0.0002 per decision) that stalling was nearly free. Raising it to -0.002 and adding a small proximity bonus (+0.001) fixed it with the same algorithm and network. Details: [`docs/opponent.md`](docs/opponent.md).
- **A deterministic student cannot clone a stochastic teacher.** Cloning the teacher's most likely action gave 96.7% agreement and a 0% win rate against the retreating bot. Cloning its sampled actions gave only 46.8% agreement and a 100% win rate. Action agreement was the wrong metric.
- **Compression cost nothing in behavior.** 93.1 KB to 10.6 KB (8.8x smaller) with the same win rates.

**The safety monitor.** AUROC 0.969 separating held-out opponents from training states at a 5% false-alarm rate. Policy plus monitor takes 87 microseconds per decision on the Pi, 0.09% of the 100 ms budget. See [`docs/safety-monitor.md`](docs/safety-monitor.md).

**The punch classifier.** 0.9974 accuracy on a held-out recording session (391 windows), 8.8 KB INT8 TFLite, 15.7 microseconds per window on the Pi. Train/test split is by session, so no test window shares frames with training.

![Accuracy versus latency versus estimated energy for each classifier variant](pose/results/pareto.png)

**The main edge-AI finding: measure the whole pipeline.** On the Pi, MediaPipe pose takes 147 ms per frame (99.7% of the frame budget) and the classifier takes 0.4 ms. Making the classifier 5.8x faster changes end-to-end throughput from 6.601 to 6.604 FPS. All of the quantization work optimized 0.3% of the pipeline, and this is only visible because the two stages were timed separately. Also, ONNX Runtime's INT8 was slower than its own FP32 on both x86 (1.8x) and ARM (1.3x), and TFLite's full-integer INT8 was fastest on both. See [`docs/pi-benchmarks.md`](docs/pi-benchmarks.md).

## How it works

```
camera -> MediaPipe pose -> INT8 punch classifier -> UDP -> Unity game
                                                                |
        opponent move <- INT8 policy + OOD monitor <- 24-number game state
                         (Raspberry Pi)
```

| stage | model | size | where it runs |
|---|---|---|---|
| Pose | MediaPipe Pose, complexity 1 | - | Pi or PC |
| Punch classifier | 1D-CNN over 8 frames x 36 features, 7 classes | 8.8 KB (INT8 TFLite) | Pi or PC |
| Opponent | PPO, distilled to an MLP 24-64-64-16 | 10.6 KB (INT8 ONNX) | Pi |
| Safety monitor | Mahalanobis distance with EMA, scripted-guard fallback | JSON | Pi |

The same runtime (`pi/main.py`) runs on the Pi or on a laptop with a USB camera.

|  |  |
|---|---|
| ![Gameplay](assets/gameplay-1.jpg) | ![Gameplay](assets/gameplay-2.jpg) |

The webcam view with the detected move and punch (left) next to the game (right), and the development setup:

![Webcam with detected punch next to the Unity game](assets/demo-split.jpg)

![Development setup: laptop running the camera pipeline, monitor running the Unity game](assets/setup-desk.jpg)

## Repository layout

| folder | contents |
|---|---|
| `game/` | Unity 6 project (URP, ML-Agents 4.2): fighters, match logic, arena, camera, audio, the UDP link to the Pi |
| `pi/` | Runtime for the Pi or laptop: pose, classifier, policy, monitor, scripted fallback, SSH bridge, benchmarks |
| `opponent/` | PPO config, distillation, quantization, evaluation against scripted bots, monitor fitting |
| `pose/` | Punch recording, dataset building, training, quantization (PTQ, QAT, a hand-written NumPy quantizer), TFLite export, Pareto plot |
| `docs/` | Results and write-ups for each part (below) |
| `logs/` | Live session logs from the Pi and the laptop camera |
| `assets/` | Images used in this README |

| document | covers |
|---|---|
| [`docs/results.md`](docs/results.md) | Every table and figure, with methods |
| [`docs/opponent.md`](docs/opponent.md) | PPO training, the reward fix, distillation, quantization |
| [`docs/punch-classifier.md`](docs/punch-classifier.md) | Dataset, models, distillation and 4-bit experiments |
| [`docs/pi-benchmarks.md`](docs/pi-benchmarks.md) | Pose time versus classifier time, runtime comparison on x86 and ARM |
| [`docs/safety-monitor.md`](docs/safety-monitor.md) | The out-of-distribution monitor |
| [`docs/getting-started.md`](docs/getting-started.md) | Running the game, camera modes, tuning |
| [`docs/assets.md`](docs/assets.md) | Third-party assets and licences |

## Quick start

### 1. Python environment

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the edge pipeline on your laptop (no Pi needed)

The trained models are included (`pi/models/`). With a USB or built-in camera:

```bash
cd pi
python main.py --laptop 127.0.0.1 --cam 0 --show \
  --clf models/student_ptq_int8.onnx --policy models/policy_ptq_int8.onnx \
  --ood models/ood.json --speed-thr 0.693 --fallback auto
```

On Windows, `pi\laptop-camera.bat` does the same. The window shows the detected move and punch.

### 3. Play the game

Open `game/` with Unity 6000.3 (see `game/ProjectSettings/ProjectVersion.txt`), open `Assets/Scenes/Show.unity`, select the `PiLink` object, set **Vision Source** to *This PC*, and press Play. Keyboard and gamepad also work with no camera. To use a Raspberry Pi instead, see [`docs/getting-started.md`](docs/getting-started.md).

> **Character art is not in this repository.** The fighters and animations are Adobe Mixamo files (about 650 MB) and are gitignored; the audio is synthesised in code. Without the art the scripts, scenes, models and all Python code are present, but the fighters will not render. See [`docs/assets.md`](docs/assets.md) for what to download and where it goes.

### 4. Reproduce the training

**Punch classifier** (`pose/`). Record your own punches, build the dataset, train, quantize, export:

```bash
cd pose
python record.py --label jab --session s01 --seconds 60     # repeat per class and session
python dataset.py
python train.py --arch student
python quantize_ptq.py && python quantize_qat.py
python to_tflite.py
python pareto.py
```

The author's recordings are not included (they are pose landmarks derived from personal camera footage), so retraining on your own data will give different numbers. The trained models and the measured results are in `pose/models/` and `pose/results/`.

**Opponent** (`opponent/`). Training needs a standalone Unity build of the `Training` scene:

```bash
mlagents-learn opponent/ppo.yaml --run-id ppo_bots_v2 --env <path-to-training-build> --no-graphics
cd opponent
python distill.py                                              # distill, PTQ, QAT
python evaluate.py --kind logits --model models/policy_ptq_int8.onnx --bots 0 1 2 3 4 --episodes 50 --sample
python fit_monitor.py                                          # fit the OOD monitor
```

Use `--sample` when evaluating the distilled policy; argmax inference drops the retreat win rate from 1.00 to 0.00 (see `docs/opponent.md`).

## Honest limitations

- The classifier is trained and tested on one person (three sessions, one held out). Cross-person generalization is untested, and the thinnest test class (`cross`) has 12 windows at the deployed frame rate.
- The Pi runs pose at 6.6 FPS, so the classifier window is resampled to match. The game works at that rate but is not as responsive as a fast PC camera.
- Energy per decision (1.4 mJ upper bound) is a software estimate from published Pi 4 board power times measured latency, not a meter reading.
- Run 2 was stopped at 1.4 M steps after repeated out-of-memory kills while reward was still rising, so the reported win rates are a floor.
- A better fighter makes out-of-distribution detection harder: monitor detection fell from 0.994 to 0.866 between runs because the stronger policy engages every opponent and the state distributions overlap more.

## License

Code is released under the MIT License (`LICENSE`). Third-party assets keep their own licences; see [`docs/assets.md`](docs/assets.md).
