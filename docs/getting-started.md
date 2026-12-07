# Shadowbox — how to make changes

Everything here is done in the Unity Editor with the **Show** scene open
(`Assets\Scenes\Show.unity`). Nothing here needs code.

---

## 1. Switch between camera control and a controller

This is **one checkbox**.

1. In the **Hierarchy** panel, click the object called **`PiLink`**.
2. In the **Inspector** on the right, find **`Pilot Player From Pi`**.

| You want | Set `Pilot Player From Pi` to | What happens |
|---|---|---|
| **Camera** — punch in real life, the Pi reads it | **ticked** ✅ | Your fighter is driven by the Raspberry Pi over the network |
| **Controller / keyboard** — play it like a normal game | **unticked** ☐ | Your fighter is driven by whatever `Player When Not Pi` says |

3. If you unticked it, look just below at **`Player When Not Pi`** and choose:
   - **`Human`** ← Xbox controller or keyboard. **This is the one you want.**
   - `BotAdvance`, `BotRandom`, `BotTurtle`, `BotFlurry`, `BotRetreat` — the computer plays *your*
     fighter instead. Only useful for testing the opponent against something consistent.

4. Press **Play**.

**Remember:** when the box is ticked, the Pi must actually be running, or your fighter just stands
there. The Pi side is started with `main.py` and the bridge with `pc_bridge.py` — see
`getting-started.md`.

> The opponent is *always* driven by the trained policy. This setting only changes **your** fighter.

### Important: ticking the box does NOT start the camera

Unity cannot turn the Pi's camera on. `PiLink` only *listens* on a UDP port — the Pi has to be
running `main.py` itself, and that is the thing that opens the camera. Tick the box with nothing
running on the Pi and you get a dead link.

You will now see this in the bottom-left corner while playing:

- **`PI LIVE | n packets | RTT ... ms`** — green. The camera is feeding.
- **`PI NOT SENDING - run main.py on the Pi ...`** — orange. Nothing is arriving.

**To actually start it,** two terminals on your PC:

```
# terminal 1 - the Pi (opens the camera)
ssh <user>@<pi-host>.local
source ~/projects/Shadowbox/.venv311/bin/activate
cd ~/projects/Shadowbox/pi
python main.py --laptop 127.0.0.1 --port-out 5105 --clf models/student_ptq_int8.onnx --policy models/policy_ptq_int8.onnx --ood models/ood.json --speed-thr 0.693 --fallback auto
```

```
# terminal 2 - the bridge, on your PC, from the Shadowbox folder
python pi\pc_bridge.py --host <user>@<pi-host>.local
```

The bridge exists because Windows Firewall blocks inbound UDP and changing that needs admin. SSH is
an *outbound* connection from your PC, which is always allowed.

**To see what the camera sees**, a third terminal: `python pi\pc_preview.py`

### Use the laptop camera (or any camera on the PC) instead of the Pi

On `PiLink` set **Vision Source = ThisPC** (default is RaspberryPi) and **Laptop Camera Index** (0 = built-in webcam, 1+ = USB/virtual cameras). Then, in an **Anaconda Prompt** from the `shadowbox` folder:

```
pi\laptop-camera.bat        <- camera 0
pi\laptop-camera.bat 1      <- camera 1
```

It runs the same `main.py` with the same models, locally, so there is **no SSH bridge and no Pi**. A window shows the camera with the detected move and punch; press `q` in it to stop. If the corner of the game says `NO CAMERA DATA`, the script is not running (or crashed - read its window). If the wrong camera opens, change the number and the matching field in Unity.

A faster camera and CPU than the Pi usually means better detection, but you lose the "runs on the edge device" part of the demo. The classifier window is resampled by timestamp to the 6.6 FPS it was trained on, so a faster camera does not break it.

### What the game does for you on camera control

Punching at a camera gives no steering and no movement, so the game fills both in:

| | behaviour | field on `PiLink` |
|---|---|---|
| Walking | automatically closes the distance when you are not punching | `Auto Advance`, `Advance Range` (stops inside punch range, never further out than Max Punch Range - 0.12 m) |
| Guarding | blocks automatically once in range and not punching | same |
| Opponent speed | his punches play at 0.70 speed (~43% longer) and he must wait 0.85 s between them | `Easier Opponent On Camera`, `Opponent Punch Speed`, `Opponent Min Gap` |
| Pi dies mid-fight | the opponent switches to a local bot so the match continues | `Bot Fallback When No Pi`, `Opponent Fallback` |

The handicap applies **only** when `Pilot Player From Pi` is ticked. On pad or keyboard the
opponent fights at full speed.

---

## 2. Other things you might want to change

| What | Where | Field |
|---|---|---|
| Fighter names | `Match` object | `Announce A` (you), `Announce B` (opponent) |
| Number of rounds | `Match` object | `Rounds` |
| Round length | `Match` object | `Round Seconds` |
| Length of each walk-out | `Match` object | `Entrance Seconds` (12 s — see note below) |
| Turn the walk-outs off entirely | `Match` object | untick `Entrances` |
| Capes on the walk-in | `Show` object | `Entrance Capes` (off) |
| Graphics quality | press **F2** while playing | cycles Low → Medium → High → Cinematic |
| Combo difficulty | `ShowGraphics` object → `ComboSystem` | `Link Seconds` — bigger = more forgiving |
| Turn combos off | `ShowGraphics` object → `ComboSystem` | untick `Buffer Player` |
| Blood on screen | `ShowGraphics` object → `ScreenFx` | `Blood`, `Blood Per Hit`, `Blood Seconds` (5 s to fully clear) |
| Win/lose card blur and zoom | `ShowGraphics` object → `ScreenFx` | `Blur Amount`, `Push In` |

**About `Entrance Seconds`:** the walk-out is *walk down the carpet* + *entrance animation*, and the
animation now plays at its natural speed (7.30 s for the current Mixamo clip). The walk gets
whatever is left. At 12 s the walk is 2.9 s ≈ 1.3 m/s, which matches the walking animation. If you
lower this below about 9 s the walk gets squeezed and he will look like he is skating.
