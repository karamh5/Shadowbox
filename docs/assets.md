# Assets and licences

The repository contains code, scenes, trained models, logs and results. It does not contain licensed or large art.

## Not in the repository (gitignored)

| asset | where it goes | source | notes |
|---|---|---|---|
| Fighters, referee, judge, ring girls (`.fbx`) | `game/Assets/Characters/` | Adobe Mixamo | Subject to the Mixamo terms of use; download your own copies. About 420 MB. |
| Fight animations | `game/Assets/Animations/` | Adobe Mixamo | About 240 MB. |
| PBR textures and HDRI | `game/Assets/ThirdParty/` | Poly Haven and ambientCG | CC0, listed below. |
| Entrance music (optional) | `game/Assets/Audio/` | your own files | Not distributed. Slots are `Music In Game` and the entrance songs on `ShowBuilder`; empty slots fall back to built-in synthesised audio. |

Without the Mixamo files the scripts, scenes and models are all present, but the fighters will not render. Import your own rigged characters and assign them on the `Fighter_A` and `Fighter_B` objects, or download the Mixamo set and place it in the folders above.

## CC0 materials used by the arena

| asset | source | author | licence | used for |
|---|---|---|---|---|
| `studio_small_09` HDRI 2K | https://polyhaven.com/a/studio_small_09 | Poly Haven | CC0 | Image-based lighting and reflection probe |
| `Concrete034` 1K PBR | https://ambientcg.com/view?id=Concrete034 | ambientCG | CC0 | Arena floor, bleacher steps |
| `Metal032` 1K PBR | https://ambientcg.com/view?id=Metal032 | ambientCG | CC0 | Corner posts, truss, hardware |
| `Fabric064` 1K PBR | https://ambientcg.com/view?id=Fabric064 | ambientCG | CC0 | Ring canvas |
| `Leather011` 1K PBR | https://ambientcg.com/view?id=Leather011 | ambientCG | CC0 | Corner pads, apron, gloves |

## Generated in code

All sound effects and the crowd are synthesised at runtime by `game/Assets/Scripts/Presentation/GameAudio.cs`. Several arena surfaces are procedurally generated PBR materials.

## Third-party software

Unity 6000.3 (URP 17.3), Unity ML-Agents 4.2.0, MediaPipe Pose, ONNX Runtime, TensorFlow Lite / LiteRT, PyTorch.
