# SHADOWBOX: Build Guide (Step 0 and Parts 3 to 7)

Written 2026-11-27. Follow it top to bottom. Every step says **which window to use**, **what the step does**, and **what you should see**. If what you see is different, stop and paste the output into the chat.

---

## 0. Read this first

### What I tested and what I could not
- **Tested here (on made-up data, all passed):** the whole Part 4 Python pipeline (windows, 1D-CNN, distillation, PTQ, QAT, your NumPy quantizer, TFLite conversion), the Part 5 policy distillation and quantization, and the OOD monitor code.
- **Not tested (I have no Unity, camera, Pi or ML-Agents here):** all the C# scripts, `env_utils.py`/`collect.py`/`eval_policy.py` (they talk to Unity), `record.py`, `pi_main.py`. Expect small bugs. Paste any red error and I'll fix it. Numbers like thresholds (`--speed-thr`, `--body-y`, `--block-y`) are starting values you tune by watching the printed output.

### The kit
One zip, `shadowbox_kit.zip`, holds every script in this guide. Unzip it **into** `C:\Users\Karam Hammouda\zero-to-hero-AI\` (the zip contains a top folder called `shadowbox`, so it merges into the folder you already made). You will get:

```
shadowbox\
  unity_scripts\   Moves.cs  Fighter.cs  Match.cs  part5\ShadowAgent.cs  part6\PiLink.cs
  pose\            record.py build_dataset.py train.py distill.py quant_*.py own_quant.py tflite_convert.py ...
  opponent\        PPO configs, collect/distill/eval/ood scripts
  pi\              pi_main.py and everything that runs on the Pi
  .gitignore
```
Your Unity project lives in `shadowbox\game` (already created in Part 2).

### Window legend
| Name used below | What it is |
|---|---|
| **[Anaconda Prompt]** | Start menu, Anaconda Prompt. Run `conda activate shadowbox` first (your prompt then starts with `(shadowbox)`). If your environment has a different name, use that. |
| **[Pi SSH]** | A terminal window connected with `ssh karamh5@karamh5.local`. Then `source ~/.venv311/bin/activate` (if that path is wrong, `ls -a ~` and look for the `.venv311` folder). |
| **[Unity]** | The Unity Editor window. |
| **[Explorer]** | Windows File Explorer. |
| **[WSL]** | Ubuntu from the Start menu (only used once, for TFLite). |

Always type `python -m pip install ...` (never plain `pip`), because of the space in your Windows username.

### Rules that carry through every part
1. Never push `LSTM-benchmark` or `VisDrone-detection`. They have their own repos.
2. One commit per project. For SHADOWBOX the only add command is `git add shadowbox`. Never `git add .` or `git add -A`.
3. `shadowbox` stays a top-level folder on `main`.

### How to use this guide to learn
Each part has three kinds of boxes:
- **Learn first**: the words and ideas you need before you start the part.
- **Learn: ...** (short boxes in the middle): why the next step exists, or what a script does.
- **Check yourself**: three questions at the end. If you can answer them in your own words, you understood the part. The answers are in brackets, so cover them first.

### Words you'll see (mini glossary)
| Word | Plain meaning |
|---|---|
| **Model** | A program whose behaviour is learned from examples instead of written by hand. Here: "given pose numbers, say which punch". |
| **Training** | Showing the model many examples so it adjusts its internal numbers (weights) to get answers right. |
| **Inference** | Using a trained model to answer. This is what the Pi does live. |
| **Dataset** | The collection of examples. Ours is your recorded punches. |
| **Conda environment** | A separate box of Python packages for one project, so versions do not clash. `(shadowbox)` in the prompt means the box is active. |
| **pip** | The tool that installs Python packages. `python -m pip` makes sure it uses the right Python. |
| **Git, commit, push** | Git saves snapshots of your folder. A commit is one snapshot. Push uploads snapshots to GitHub. |
| **IP address** | A computer's address on your home network (laptop 192.168.1.212, Pi 192.168.1.83). |
| **Port** | A numbered mailbox on a computer. A program listens on one port so messages reach the right program. |
| **UDP** | A fast way to send small messages with no handshake. A message can be lost, which is fine for live data. |
| **SSH / scp** | SSH opens a terminal on the Pi from your laptop. scp copies files between them. |
| **FP32 / INT8** | Numbers stored in 32 bits (precise, big) versus 8 bits (rough, small and fast). Shrinking a model to INT8 is "quantization". |
| **ONNX** | A standard file format for trained models, so different programs can run the same model. |
| **Latency** | How long one answer takes (milliseconds or microseconds). |
| **FPS** | Frames per second: how many camera pictures are processed each second. |
| **GPU** | The graphics chip. It trains models much faster than the main processor. Yours is the RTX 3060. |

### Dates that matter (today is Fri 2026-11-27)
From your Career Outline: **Mon Nov 30** Erik check-in (the plan says attach the OOD demo), **Sun Dec 13** the YOLO and time-series projects are due, **Sun Dec 20** you send Erik the finished SHADOWBOX repos, report and video. I do not have the SHADOWBOX course deadlines, so look those up on Canvas and put them in the table.

| When | Goal | Parts |
|---|---|---|
| Fri Nov 27 to Sat Nov 28 | Game playable with bots and keyboard | Step 0, Part 3 |
| Sun Nov 29 to Mon Nov 30 | Start PPO training running in the background (it is slow, so start early). Record punch data while it trains | Part 5.1 to 5.2, Part 4.1 to 4.3 |
| Early December | Punch reader done and quantized. Opponent distilled, quantized, OOD monitor tuned | Part 4, Part 5 |
| Before Dec 13 | Spend what is needed on YOLO and time-series. Do not let them slide | not in this guide |
| Dec 14 to 18 | Pi integration, human test, demo video, reports | Parts 6 and 7 |

**An honest note on Nov 30.** The OOD on/off demo needs the opponent trained, distilled and the monitor tuned (end of Part 5). That will not exist by Monday. For the Erik check-in I would send a short clip of the game running with the bots plus the PPO training curve, say the OOD demo is coming in the Dec 20 package, and not promise a date I cannot hit. Tell me and I will draft that message.

---

## Step 0. Unzip the kit (2 minutes)

**[Explorer]** Unzip `shadowbox_kit.zip` into `C:\Users\Karam Hammouda\zero-to-hero-AI\` (right-click the zip, Extract All, set the destination to that folder, agree to merge). Check that `shadowbox\unity_scripts\Fighter.cs` exists.

> **Learn: what is in the kit?** Scripts are small text files of code. You do not need to write them. The guide tells you when to run each one and explains what it does. Each part below starts with a "Learn first" box. Read it before the steps, because it explains the words the steps use.

---

## Part 3. Build the Unity boxing game (about 3 to 4 hours)

You are building: a ring, two boxers with 16 moves, health and stamina, three scripted bots, keyboard and Xbox control, and a printed 24-number state. The scripts are already in the kit.

### Learn first: Unity and how the game works

**Unity words**
| Word | Plain meaning |
|---|---|
| **Scene** | One "level": everything in the world. Ours is a ring with two boxers. |
| **GameObject** | Any object in the scene (a cube, a camera, a fighter). By itself it does nothing. |
| **Component** | A feature you attach to a GameObject: a position, a mesh, an **Animator**, or your own script. A boxer is a GameObject with an Animator and a `Fighter` script. |
| **Script** | A C# file with your game logic. When it is attached to a GameObject, Unity runs it. |
| **Inspector** | The right-hand panel that shows and edits a selected object's components. |
| **Project window / Console** | Project = your files. Console = Unity's error and message log. Red text there means something is broken. |
| **Mixamo** | A free Adobe website with ready-made characters and animations, so you do not have to animate by hand. |
| **Humanoid rig** | A tag telling Unity "this has a human skeleton (head, arms, hands...)". That lets any human animation play on any human character. It also lets the script find the hand and head bones. |
| **Animation clip** | One recorded motion, such as a jab. |
| **Animator** | The component that plays clips on a character. We leave its Controller empty and let our script choose the clip. |

**The big idea.** A game for an AI must be made of clear rules. Every fraction of a second, each boxer does: read what the player or bot wants → start that move → play its animation → check whether a punch hit → update health and stamina. The AI will later learn by trying moves in this exact game, so any loophole you leave (for example one move that is too strong) is a loophole the AI will find and abuse. That is why Part 3 asks you to tune fairness.

**A move has three phases** (this is a standard fighting-game idea):
- **Startup**: the wind-up, no damage yet.
- **Active**: the short window when the punch can hit.
- **Recovery**: the fighter is stuck finishing the move and cannot do anything else.
`Moves.cs` stores these times, plus damage and stamina cost, for all 16 moves. A slow big punch (rear uppercut) does more damage but has a long startup and recovery, so it is risky. That risk-and-reward is what makes the AI have to think.

**What the three scripts do**
| Script | Job |
|---|---|
| `Moves.cs` | A list of the 16 moves and a table of numbers for each (timing, damage, stamina). Change numbers here to rebalance the game. |
| `Fighter.cs` | One boxer. Each tick it (1) asks its controller for a move (keyboard, bot, or, later, the Pi), (2) plays the animation, (3) moves the boxer, (4) checks whether its punch landed, (5) updates health and stamina. It also produces the **24-number state**. |
| `Match.cs` | The referee. Runs the clock, ends the round when someone's health hits 0 or time runs out, draws the bars, and shows the 24 numbers. |

**Why 24 numbers?** The AI cannot see the screen. It only gets a short list of numbers describing the situation: both health and stamina (4), where the opponent is relative to me (3), how close I am to each ring wall (4), what move each of us is doing and how far through it (6), whether either of us is blocking or what kind of punch the opponent throws (5), time left (1), and who has landed more hits (1). A good state contains what a human would need to decide the next move, and nothing hidden.

**Hit detection.** In Part 3 a hit counts when the glove bone is within `hitRadius` of the opponent's head or chest during the Active phase. (In Part 5 we switch to a simpler distance rule, and I explain why there.)

### 3.1 Get a character and animations from Mixamo (45 to 60 min) [Browser]
1. Go to **mixamo.com** and sign in with a free Adobe account.
2. **Characters** tab: click a character (for example **Y Bot**). Click **Download**. Format **FBX for Unity (.fbx)**, Pose **T-pose**. Save as `Fighter.fbx`.
3. **Animations** tab: for each row below, search, click a result, and check it plays. Click **Download**. Tick **In Place** if the option appears. Format **FBX for Unity**, Skin **Without Skin**, Frames per second **30**, Keyframe Reduction **none**. Rename each file exactly as shown.

| # | Move | Mixamo search | Save as |
|---|---|---|---|
| 0 | Idle | boxing idle | `00_Idle.fbx` |
| 1 | Forward | walk | `01_Forward.fbx` |
| 2 | Back | walk backwards | `02_Back.fbx` |
| 3 | StepLeft | strafe left | `03_StepLeft.fbx` |
| 4 | StepRight | strafe right | `04_StepRight.fbx` |
| 5 | Jab | jab | `05_Jab.fbx` |
| 6 | Cross | cross punch | `06_Cross.fbx` |
| 7 | LeadHook | hook punch | `07_LeadHook.fbx` |
| 8 | RearHook | hook punch (a different one) | `08_RearHook.fbx` |
| 9 | LeadUpper | uppercut | `09_LeadUpper.fbx` |
| 10 | RearUpper | uppercut (a different one) | `10_RearUpper.fbx` |
| 11 | BodyJab | body punch, or jab again | `11_BodyJab.fbx` |
| 12 | BodyCross | body punch, or cross again | `12_BodyCross.fbx` |
| 13 | Block | boxing block or guard | `13_Block.fbx` |
| 14 | SlipLeft | dodge or slip | `14_SlipLeft.fbx` |
| 15 | SlipRight | dodge or slip (the other way) | `15_SlipRight.fbx` |

I cannot confirm every name exists on Mixamo. Pick the closest clip. If a move has no match, reuse a similar clip (two slips can be the same file, body punches can reuse jab and cross). The game rules do not depend on the animation looking perfect.

### 3.2 Import into Unity (15 min) [Unity]
1. In the **Project** window (bottom), right-click **Assets**, **Create, Folder**, name it `Models`. Do it again for `Animations` and `Scripts`.
2. In **[Explorer]**, drag `Fighter.fbx` into the Unity Project window's `Models` folder. Drag the 16 clip files into `Animations`.
> **Why Humanoid?** Mixamo clips are recorded on a human skeleton. Setting Humanoid maps every clip's bones onto your character's bones, so the clips play correctly, and it lets the script ask Unity for "the right hand" to do hit checks.

3. Click `Fighter.fbx`. In the **Inspector** (right side) open the **Rig** tab, set **Animation Type** to **Humanoid**, click **Apply**. A green tick near the Avatar line means it worked.
4. Select all 16 clip files (click the first, shift-click the last). **Rig** tab, **Humanoid**, **Apply**.
5. Loops: select `00_Idle`, `01_Forward`, `02_Back`, `03_StepLeft`, `04_StepRight` and `13_Block` together. Inspector, **Animation** tab, tick **Loop Time**, click **Apply**. Leave punches and slips unticked.

### 3.3 Add the scripts [Explorer then Unity]
1. In **[Explorer]**, copy `Moves.cs`, `Fighter.cs`, `Match.cs` from `shadowbox\unity_scripts\` into `shadowbox\game\Assets\Scripts\`.
2. Click back into **[Unity]**. It recompiles (a spinner bottom right).
3. Open the **Console** (Window, General, Console). **You should see zero red errors.** Red errors: paste them to me. A yellow warning is fine.

### 3.4 Build the scene [Unity]
1. **Input setting.** Edit, Project Settings, Player, Other Settings, **Active Input Handling** = **Input System Package (New)** (or Both). If you change it, Unity restarts.
2. **Ring.** GameObject, 3D Object, Cube. Name `Ring`. Position `(0, -0.1, 0)`, Scale `(6.4, 0.2, 6.4)`.
3. **Camera.** Click Main Camera. Position `(0, 3.2, -6)`, Rotation `(25, 0, 0)`.
4. **Fighters.** Drag `Fighter.fbx` from the Project window into the scene twice. Rename them `Fighter_A` (Position `0, 0, -1.2`) and `Fighter_B` (Position `0, 0, 1.2`). Make two materials (Assets, Create, Material), one blue and one red, and drag each onto its fighter.
> **Why is the Controller empty?** Unity's normal Animator Controller is a state diagram you draw by hand. We play clips straight from code instead, because the move the AI picks decides which clip plays.

5. **Animator.** Each fighter must have an **Animator** component with the **Controller** field **empty**. The script drives the animation. If the Avatar field is empty, drag the Avatar from `Fighter.fbx` into it.
6. **Fighter script.** Click `Fighter_A`, Add Component, `Fighter`. Set **Opponent** = `Fighter_B`, **Controller** = **Human**. Click `Fighter_B`, add `Fighter`, **Opponent** = `Fighter_A`, **Controller** = **BotAdvance**. Leave **Analytic Hits** and **Fixed Step** unticked for now.
7. **Clips.** On `Fighter_A`, find **Clips**, set **Size** to 16. In the Project window, click the little arrow on each animation file to expand it; drag the clip inside (named `mixamo.com`) into slots 0 to 15 in the table's order. Then right-click the **Fighter** component title, **Copy Component**. On `Fighter_B` right-click its Fighter title, **Paste Component Values**. Re-set B's **Opponent** = `Fighter_A` and **Controller** = `BotAdvance`.
8. **Match.** GameObject, Create Empty, name `Match`, Add Component `Match`. Set **A** = `Fighter_A`, **B** = `Fighter_B`.

### 3.5 Play and tune [Unity]
Press **Play**. You should see two green/red bars with yellow stamina bars, a timer, and a line of 24 numbers at the bottom.

- **Keyboard:** W/A/S/D move, **J** jab, **K** cross, **U** and **I** hooks, **O** and **P** uppercuts, hold **Shift** with J/K for body shots, **B** block, **Q**/**E** slips, **R** restart the round.
- **Xbox controller:** left stick moves, **A** jab, **B** cross, **X** lead hook, **Y** rear hook, **LB**/**RB** uppercuts, hold **LT** with A/B for body, **RT** block, D-pad left/right slips.
- **Bots:** stop Play, click `Fighter_B`, change **Controller** to `BotRandom`, play; then `BotRetreat`, play. Each should behave differently (random flails, advance walks in and jabs, retreat backs off).

Fixes for the common problems:
| Problem | Fix |
|---|---|
| Fighters slide around but do not animate | A clip slot is empty or you dragged the whole file instead of the `mixamo.com` clip inside it. Re-do step 3.4.7. |
| Punches never land | The hit window does not match the animation. Watch when the glove is fully out. In `Moves.cs` change that move's first number (`startup`) to match, and raise **Hit Radius** on both Fighters to 0.6. |
| One bot wins by spamming | Lower that move's damage or raise its stamina cost in `Moves.cs`. |
| Keyboard does nothing | Click once inside the Game window first. Check 3.4.1. |
| Console error `InputSystem` not found | Window, Package Manager, Unity Registry, install **Input System**. |

> **Why tune now?** You are doing "game balance". If the opponent AI later wins by spamming one move, the AI is not smart, the game is broken. Fixing numbers here is easier than explaining a broken AI in your report.

Play several rounds against each bot. It should be possible to win but not trivial. This is also when you decide the **fairness** that PPO will later learn against, so spend the time.

### 3.6 Save to Git [Anaconda Prompt]
First stop large or private files from going to GitHub. In **[Explorer]** create `shadowbox\game\.gitignore` (New, Text Document, rename to `.gitignore`) containing:
```
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
*.csproj
*.sln
Assets/Models/
Assets/Animations/
```
(The last two lines keep the Mixamo files out of the public repo. Mixamo's terms may not allow re-uploading the raw assets, so put the search terms from the table in your README instead.)

```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI"
git add shadowbox
git status
```
- *You should see:* a few hundred files at most, mostly under `shadowbox/game/Assets` and `ProjectSettings`. If you see thousands or anything named `Library`, stop and paste the list.

```
git commit -m "shadowbox: unity boxing game (ring, 16 moves, bots, controller)"
git push origin main
```

> **Learn: why `.gitignore`?** It tells Git which files never to upload. Unity's `Library` folder is a huge cache that Unity rebuilds by itself, so it must never go to GitHub.

**Check yourself (Part 3)**
1. What are the three phases of a move, and why does a slow punch need a long recovery? [Startup, Active, Recovery. The long recovery is the price for high damage, so a missed big punch leaves you open.]
2. Why does the AI get 24 numbers and not the screen? [Training needs a small, fast, exact description of the situation. Pictures would be far slower to learn from.]
3. Why do we balance the game before training? [The AI exploits any loophole, so an unbalanced game produces an AI that wins for the wrong reasons.]

### Part 3 is done when
- [ ] Both fighters animate through all 16 moves
- [ ] Punches land and health and stamina bars change
- [ ] The 24-number state line updates live
- [ ] The three bots behave differently
- [ ] The controller or keyboard plays the full move set
- [ ] A round feels fair against each bot

---

## Part 4. Build the punch reader (ENGR 418)

Goal: from a webcam, decide which punch you threw (jab, cross, lead hook, rear hook, lead uppercut, rear uppercut, or guard/no punch), then shrink the model to INT8, and measure it on the Pi.

**How it works (so the steps make sense).** MediaPipe finds 33 body points per frame. We keep 9 (nose, shoulders, elbows, wrists, hips), centre them on the shoulders and divide by shoulder width, so it does not matter where you stand. A punch is a short burst of wrist movement, so we cut an **8-frame window at about 10 FPS (0.8 s)** around each burst. A small 1D-CNN reads the window and outputs one of 7 classes. Body shots, blocking, stepping and slipping are handled by simple rules in Part 6 (the classifier has no body-shot class).

Why 10 FPS: your Pi runs pose at about 10.45 FPS, so we record at 30 FPS on the laptop and keep every 3rd frame, which makes training data look like what the Pi will see.

### Learn first: how a computer can read a punch

**Pose estimation.** *MediaPipe Pose* is a ready-made model from Google. Given one camera picture it returns 33 **landmarks**: the (x, y) position of the nose, shoulders, elbows, wrists, hips, knees and so on. x and y are fractions of the image (0 to 1). It does not know what a punch is. We add that.

**Why normalise?** If you stand closer to the camera or a bit to the left, every number changes, even though the punch is the same. So we subtract the middle of your shoulders (so the middle becomes the origin) and divide by shoulder width (so size no longer matters). Example: wrist 0.9 shoulder-widths to the right of centre means the same thing wherever you stand.

**Window.** One frame is a snapshot. A punch is a *movement*, so the model looks at 8 frames in a row (0.8 s at 10 FPS). We also add **velocity** (how much each point moved since the last frame), so each frame has 18 positions and 18 velocities = 36 numbers, and each window is 8 × 36.

**The model: a 1D-CNN.** A *neural network* is layers of simple maths with adjustable weights. A *convolution* slides a tiny filter (here 3 frames wide) along the window and responds when it sees a pattern, such as "right wrist shooting forward then coming back". Several filters look for different patterns, the results are averaged over time, and the last layer outputs 7 scores, one per class. The biggest score wins. "1D" means it slides along time only.

**Classes.** guard (not punching), jab, cross, lead hook, rear hook, lead uppercut, rear uppercut. Guard is needed so the model can say "nothing happened".

**Words you will meet**
| Word | Plain meaning |
|---|---|
| **Train / test set** | The model learns from the train set. The test set is held back to see how it does on data it never saw. |
| **Accuracy** | Percent of windows labelled correctly. |
| **Precision / recall / F1** | Precision: of the times it said "jab", how many were jabs. Recall: of all real jabs, how many it found. F1 combines both. **Macro-F1** averages F1 over classes equally, so a rare class counts as much as a common one. |
| **Confusion matrix** | A grid of true class vs predicted class. Off-diagonal numbers show which punches get mixed up. |
| **Overfitting** | The model memorises the training data and does worse on new data. Train accuracy high, test accuracy low. |
| **Epoch / loss** | One pass through all the training data / a number measuring how wrong the model is. Loss should go down. |

### 4.1 Install the extra packages [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\pose"
python -m pip install onnx onnxruntime matplotlib scipy "numpy==1.23.5"
```
- *What it does:* adds ONNX tools and plotting. The last part pins NumPy so nothing else breaks.
- *You should see:* "Successfully installed". If pip complains about a NumPy conflict, paste it to me.

### 4.2 Test the camera and pose (5 min) [Anaconda Prompt]
```
python record.py --label jab --session test --seconds 10
```
- *What it does:* opens your webcam, counts down 5 s, records 10 s of pose, saves `data\raw\test_jab.npz`.
- *You should see:* a window with a skeleton drawn on you, then `saved ...: 300 frames, ~30 FPS, 0.x% frames with no body found`.
- *Check:* "no body found" under 5%. If higher, back up from the camera so your head, shoulders and hands are all in view, and add light.
- Delete the test file in **[Explorer]**: `shadowbox\pose\data\raw\test_jab.npz`.

If the window does not open, change `--cam 0` to `--cam 1`.

### 4.3 Record your data (about 45 minutes in total) [Anaconda Prompt]
> **Learn: why four sessions, two lightings, and split by session?** Windows cut from the same recording look almost identical. If you shuffled all windows and took some for the test set, near-copies of training windows would be in the test set, and accuracy would look great for the wrong reason. This mistake is called **data leakage**. Holding out a whole recording, filmed under different lighting, is a fair test: it asks "does this work on a new day?"

Setup: camera at chest height, about 2 m away, you facing it, whole upper body visible. **Use the same camera angle and distance you will use with the Pi later.** Stand in the stance you will always use. The code assumes your **left hand leads** (orthodox). If you are southpaw, tell me before recording.

Rules: **each recording is one class, 60 seconds, about one punch every 1.5 seconds**, going back to your guard in between. Exaggerate the form slightly and keep it consistent. Do not mix classes in one recording.

One full round (all 7 classes) in a single command, about 8 minutes:
```
for %L in (jab cross lead_hook rear_hook lead_upper rear_upper guard) do python record.py --label %L --session s01
```
- *What it does:* records jab, then cross, and so on. Each one has a 5 second countdown, so reset your stance during it.
- For **guard** recordings: stay in your guard and move naturally: bounce, weave your head, shuffle your feet, drop your hands and raise them. No punches.

Do **four rounds**: `s01`, `s02`, `s03`, `s04`. Make `s01` and `s02` in your normal lighting and **`s03` and `s04` with different lighting** (curtains closed or open, lamp on or off). The last session of each class (`s04`) automatically becomes the **test set**, so the model is tested on a recording it never saw, in different lighting. That is the "split by session, never by frame" rule.

Each round gives about 40 reps per punch, so four rounds is about 160 reps per punch, which matches your target of about 150.

### 4.4 Build the dataset [Anaconda Prompt]
```
python build_dataset.py
```
- *What it does:* aligns every punch on its fastest wrist frame, cuts 8-frame windows, makes three copies per recording (shifted by one frame each, since we keep every 3rd frame), and splits train and test by session.
- *You should see:* `test sessions: ['s04']`, then a table of windows per class, and `mean punch-speed threshold 0.xxx`.
- *Check:* every punch class should have **at least about 100 training windows** and 30 or more test windows. If one is very low, that recording had few clean punches. Re-record it.
- Note the threshold number. The Pi uses it later.

### 4.5 Train the teacher, the student, and distill [Anaconda Prompt]

> **Learn: teacher, student, distillation.** A big model (teacher) is more accurate but slower. A tiny model (student) is fast but, trained alone, a bit worse. **Distillation** trains the student to copy the teacher's *probabilities*, not just the right answer. If the teacher says "hook 70%, uppercut 25%", that tells the student that hooks and uppercuts look alike, which is extra information the plain label does not carry. A "temperature" setting softens the probabilities so that small ones still teach something.
>
> **What the scripts do.** `train.py` loops over the training windows in small batches, measures the loss, and nudges the weights to lower it (the *Adam* optimiser). It adds a little random noise and scaling to each batch (*augmentation*) so the model does not memorise exact numbers. Class weights stop the many guard windows from drowning out punches.
```
python train.py --arch teacher
python train.py --arch student
python distill.py
```
- *What they do:* `teacher` is the bigger model (about 89 KB). `student` is the tiny model trained from scratch (about 15 KB). `distill.py` trains the tiny student again while copying the teacher's soft answers, which usually beats training it alone. Each line adds a row to `results\results.csv`.
- *You should see:* `accuracy 0.xx macro-F1 0.xx` for each, a per-class table, and `results\confusion_teacher.png`.
- *What is a good result:* on real data I would expect somewhere around 80 to 95 percent, and I cannot promise a number. Hooks vs uppercuts are the likely confusions. If accuracy is poor: re-record the confusing classes with a bigger, cleaner motion, or add recordings (new session numbers, then re-run `build_dataset.py`).

**Optional BoxingVI pretraining** (your outline says "pretrain on BoxingVI, fine-tune on mine"). Do this after the pipeline works end to end once.
1. Check the dataset's **licence and how to download it**, and note both in your report.
2. Download it and unzip it somewhere, for example `C:\data\BoxingVI`.
3. `python boxingvi_extract.py --root "C:\data\BoxingVI"`. It assumes one sub-folder per punch with a name containing jab, cross, lead hook, and so on. If yours is organised differently (a CSV of labels, say), paste me the folder layout and I will change the script.
4. `python train.py --arch teacher --pretrain data\boxingvi.npz`, then repeat for the student and `python distill.py`.
5. Report accuracy with and without pretraining.

### 4.6 Quantize to INT8 [Anaconda Prompt]

> **Learn: what is quantization?** A model's weights are normally FP32 (32-bit decimals). Quantization stores them as small whole numbers. For INT8 the weights are squeezed into -128..127:
>
> `q = round(x / scale)` and back: `x ≈ q × scale`, where `scale = biggest |weight| / 127`.
>
> Example with a weight of 0.37 and biggest weight 1.0: scale = 1/127 = 0.00787, q = round(0.37 / 0.00787) = 47, back = 47 × 0.00787 = 0.3701. Almost exact. With 4 bits (-8..7): scale = 1/7 = 0.143, q = 3, back = 0.429. Error 0.059, much worse. That is why INT4 usually hurts accuracy.
>
> Why bother? 8-bit numbers take 4× less memory, and chips can do 8-bit maths faster and with less energy. On a Raspberry Pi that matters.
>
> **PTQ (post-training quantization):** quantize a finished model. It needs **calibration**: run a few hundred real inputs through to see the range of values in each layer, so the scales fit the real data.
> **QAT (quantization-aware training):** fine-tune the model while it *pretends* to be INT8 (fake-quantization), so the weights learn to survive rounding. Usually more accurate at low bit widths, but more work.
> **Your own quantizer** (`own_quant.py`) does the same maths in plain NumPy. It is your cross-check: if the big libraries and your simple version agree, you understand what the libraries are doing.
> **ONNX Runtime and TFLite** are two different programs that run quantized models. Showing results on both proves the result is not a quirk of one tool.
```
python quant_ptq.py
python quant_qat.py
python own_quant.py 8
python own_quant.py 4
```
- **PTQ** (post-training quantization): converts the finished model to INT8 using a few hundred of your training windows to measure value ranges ("calibration").
- **QAT** (quantization-aware training): fine-tunes the model while pretending to be INT8, then exports it. In this file the exported graph keeps a separate BatchNorm step, so the QAT file can be **larger and slower** than PTQ. Report that honestly, it is a real finding.
- **own_quant.py**: your own NumPy quantizer (the "check against my own quantizer" item). It prints accuracy and **agreement with FP32 and with the ONNX Runtime PTQ model**. Running it with `4` simulates 4-bit weights, which covers your "INT4 where it runs" item (labelled as simulated, since no runtime here executes real INT4).
- *You should see:* accuracy and macro-F1 for each, and agreement numbers close to 1.000.

**Second runtime (the course asks for TFLite or ExecuTorch).** [WSL]
```
cd "/mnt/c/Users/Karam Hammouda/zero-to-hero-AI/shadowbox/pose"
python3 -m venv ~/sbenv && source ~/sbenv/bin/activate
python -m pip install tensorflow torch scikit-learn numpy matplotlib scipy onnxruntime
python tflite_convert.py
```
- *What it does:* rebuilds the student in Keras with identical weights, checks it matches PyTorch (`Keras vs PyTorch max difference` should be tiny), converts it to a full-integer INT8 `.tflite`, and records accuracy and latency. If you already have a WSL environment with TensorFlow, use that and just add torch.
- If a version error appears, paste it to me.

### 4.7 Make the headline plot [Anaconda Prompt]

> **Learn: Pareto plot.** A model that is both more accurate and faster beats another one outright. Models that nobody beats on both axes form the "Pareto front". Plotting accuracy against latency shows the trade-off at a glance, which is the main result of a quantization study.
```
python plot_results.py
```
- *What it does:* writes `results\accuracy_vs_latency.png` from `results\results.csv`. This is your Pareto plot, with accuracy against latency. Later add energy per inference as marker size (formula in 4.8) or as a second plot.

### 4.8 Copy to the Pi and benchmark [Anaconda Prompt, then Pi SSH]
**From the laptop** (the folder `~/shadowbox/pi` is created if missing):
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox"
ssh karamh5@karamh5.local "mkdir -p ~/shadowbox/pi/models"
scp -r pi karamh5@karamh5.local:~/shadowbox/
scp pose\models\student_distilled_ptq_int8.onnx pose\models\student_distilled_fp32.onnx pose\models\student_qat_int8.onnx pose\models\student_int8.tflite karamh5@karamh5.local:~/shadowbox/pi/models/
```
**[Pi SSH]**
```
source ~/.venv311/bin/activate
cd ~/shadowbox/pi
python -m pip install onnxruntime psutil
python -m pip install "numpy<2"
python bench_pi.py --model models/student_distilled_ptq_int8.onnx --frames 300
python bench_pi.py --model models/student_distilled_fp32.onnx --frames 300
python bench_pi.py --model models/student_qat_int8.onnx --frames 300
```
- *What it does:* runs the real camera, MediaPipe, and your classifier on the Pi and prints **pose time and classifier time separately**, plus FPS and CPU use. Move around in front of the camera while it runs.
- *You should see:* about 10 FPS, `pose_ms` around 90 to 100, and `classifier_ms` a tiny fraction of a millisecond. **That is the "why quantizing may not be faster" paragraph:** the classifier takes microseconds and pose takes about a hundred milliseconds, so pose dominates and no classifier trick can change the frame rate. Check your own numbers before writing that.
- If `pip install onnxruntime` upgrades NumPy and MediaPipe breaks, the second pip line fixes it.

TFLite on the Pi (try it; if no wheel exists for the Pi, benchmark TFLite on the laptop and say so in the report):
```
python -m pip install ai-edge-litert
python bench_tflite.py models/student_int8.tflite
```

> **Learn: why pose dominates.** Your total time per frame is *pose time + classifier time*. Pose is a big neural network (about 95 ms on your Pi). The classifier is tiny (microseconds). Making the classifier 2× faster saves almost nothing from the total. This is Amdahl's law: speeding up a small part of the work barely helps. It is a good result to explain, even though it is a "negative" one.

**Energy estimate (software, label it as an estimate).** Your outline's formula: `power = idle + (full load - idle) × CPU use`, then `energy per inference = power × latency`. Look up a published idle and full-load power figure for the Raspberry Pi 4 Model B (Raspberry Pi's own documentation has them), cite it in the report, and state that this mostly mirrors latency. `bench_pi.py` prints CPU use; apply the formula yourself.

### 4.9 Save to Git [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI"
git add shadowbox
git status
git commit -m "shadowbox: punch reader (pose pipeline, 1D-CNN, distillation, INT8 PTQ/QAT, Pi benchmark)"
git push origin main
```
The `.gitignore` keeps raw recordings out. The small `.onnx` and `.tflite` models are fine to commit.

**Check yourself (Part 4)**
1. Why do we divide by shoulder width? [So the numbers describe the pose, not your distance from the camera.]
2. Why is the test set a whole separate recording session? [To avoid data leakage, so the score reflects how it works on genuinely new data.]
3. If INT8 is 4× smaller, why might the Pi not run the whole pipeline faster? [Pose estimation takes about 95 ms and dominates, the classifier takes microseconds.]

### Part 4 is done when
- [ ] Accuracy, per-class F1 and a confusion matrix for teacher and student
- [ ] PTQ, QAT, your NumPy quantizer (8-bit and simulated 4-bit), ONNX Runtime plus TFLite numbers in one table
- [ ] Pose time and classifier time measured separately on the Pi
- [ ] One accuracy-vs-latency plot and the "pose dominates" paragraph backed by your numbers

---

## Part 5. Build the opponent (CMPE 401)

Goal: a PPO boxer trained in your Unity game, shrunk to a tiny INT8 MLP that runs on the Pi, with an out-of-distribution (OOD) monitor that hands control to a scripted guard when the human acts unlike anything it trained against.

**Big picture of the pipeline.**
`PPO teacher (Unity + ML-Agents)` → `self-play` → `distill into a 24-64-64-16 MLP` → `INT8 (PTQ and QAT)` → `check win rates` → `OOD monitor tuned on held-out bots` → `Pi`.

### Learn first: reinforcement learning (RL)

In Part 4 the model learned from labelled examples (supervised learning). Here nobody can label "the right move", so the AI learns by **trial and error** and a score. That is reinforcement learning.

| Word | Plain meaning (boxing version) |
|---|---|
| **Agent** | The learner: the AI boxer. |
| **Environment** | The world it acts in: your Unity game. |
| **Observation** | What the agent sees: the 24 numbers. |
| **Action** | What it chooses: one of the 16 moves. |
| **Reward** | A score after each step. Ours: +0.02 per point of damage dealt, -0.02 per point taken, a tiny time penalty, and +1 for winning or -1 for losing at the end. |
| **Episode** | One round, from start to the end bell. |
| **Policy** | The agent's brain: a function from observation to action. It is a small neural network. This is what we train, shrink and run on the Pi. |

**The learning loop.** Start with a random policy. Play many rounds. Moves that led to higher total reward are made more likely, the others less likely. Repeat for a million steps.

**PPO (Proximal Policy Optimization).** The most common RL algorithm. "Proximal" means each update changes the policy only a small amount (the `epsilon: 0.2` setting), because big jumps can destroy what it already learned.

**ML-Agents.** Unity's package that connects a game to a Python trainer. Unity holds the game and the agent. Python runs PPO (with PyTorch). They exchange observations, actions and rewards over a local port (5004).

**Self-play.** If the AI only ever fights the same simple bots, it learns to beat just them. In self-play it also fights older copies of itself, so the opponent keeps getting harder. **ELO** is the chess-style rating that goes up when you beat strong opponents. A rising ELO means it is genuinely improving.

**Distillation for RL (behaviour cloning).** The trained policy is the teacher. We record the states it saw and the moves it picked, then train a much smaller network to copy those choices (ordinary supervised learning again). It is smaller so it runs fast on the Pi, then quantized to INT8.

**Out-of-distribution (OOD).** The policy only knows situations like the ones it practised. A real human may do something none of the bots did, and the policy may then act badly without warning. An OOD monitor measures "how unlike my training experience is this situation?" and, when the answer is "very", hands control to a simple, safe scripted policy. Think of a self-driving car trained in sunshine meeting snow.

### 5.0 Put the new script versions in and switch on training mode [Unity]
The `Fighter.cs` and `Match.cs` you installed in Part 3 already contain the training switches. Nothing to replace.

Why switches exist: ML-Agents trains at up to 20x speed, and Unity's animation bones do not move correctly at that speed, so the glove-bone hit test fails. In training mode a punch lands if the fighters are close enough, and the fight runs at a fixed 50 steps per game second. **Train and test with these ON, and keep them ON for the final demo, so the opponent faces the same physics it trained in.**

> **Learn: why this switch?** At 20× speed Unity does not play animations frame-by-frame at a normal pace, so the glove bone can jump past the opponent in one tick and the bone-based hit test misses. A distance test does not depend on animation, so it is reliable at any speed. Training and testing must use the same rule, otherwise the AI learns physics that does not exist in the final game.

1. Click `Fighter_A` and `Fighter_B`: tick **Analytic Hits** and **Fixed Step**. Leave **Analytic Reach** at 1.45.
2. Click `Match`: tick **Fixed Step**, **untick Auto Reset**.
3. **Replay Part 3 once with these on** (Controller Human on A, BotAdvance on B). Punches should still land at roughly the range they did before. If punches land from too far or never land, change **Analytic Reach** (the BotAdvance bot stops walking at 1.25, so reach must be above that).

### 5.1 Install ML-Agents in Unity and add the agent [Unity]
1. **Window, Package Manager.** Top-left dropdown **Unity Registry**. Search **ML Agents**. Install it. Note its version number.
2. Copy `shadowbox\unity_scripts\part5\ShadowAgent.cs` into `game\Assets\Scripts\`. Wait for the compile. The Console must show **no red errors**.
3. Click `Fighter_A`. Add Component **ShadowAgent**. Set **Me** = `Fighter_A`. **Randomise Bots** ticked. **Bot Mix** 0.
> **Learn: what those fields mean.** *Behavior Name* is the label that ties the Unity agent to the entry in the training file. *Space Size 24* is how many numbers the agent sees, which must match `Observe()`. *Discrete branch of size 16* means "choose exactly one of 16 options" (the 16 moves). *Decision Period 5* means the agent decides once every 5 physics steps = 0.1 s, about 10 decisions a second. We use the same 10 Hz in the final game so the AI plays at the speed it practised.
>
> **What `ShadowAgent.cs` does.** `CollectObservations` hands over the 24 numbers. `OnActionReceived` takes the chosen move, passes it to the fighter, then adds the reward (damage dealt minus damage taken, a tiny time cost, plus +1 or -1 when the round ends) and ends the episode. `OnEpisodeBegin` resets the ring and picks which bot to fight.

4. Still on `Fighter_A`, Add Component **Behavior Parameters** and set:
   - **Behavior Name** `ShadowBoxer` (exactly)
   - **Vector Observation, Space Size** `24`, **Stacked Vectors** `1`
   - **Actions, Discrete Branches** `1`, **Branch 0 Size** `16`
   - **Behavior Type** `Default`
5. Add Component **Decision Requester**: **Decision Period** `5`, **Take Actions Between Decisions** **unticked**.
6. On the ShadowAgent (it is an Agent), **Max Step** `0` (the Match script ends rounds).
7. **Test it:** press **Play** with no Python running. The round runs, A mostly stands still (no brain yet), a bot beats it up, the round resets by itself, and the Console has no errors. Stop Play.

If the Console complains about the Python communicator or package version, tell me the ML-Agents package version you installed and the text of the message. Your Python side is `mlagents==1.1.0`; the Unity package has to be a release that pairs with it.

### 5.2 Baseline: train PPO against the bots [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\opponent"
mlagents-learn shadowbox_ppo.yaml --run-id=baseline1 --time-scale=20
```
> **Learn: the training file (`shadowbox_ppo.yaml`).** `batch_size` and `buffer_size`: how many experiences are used per update and collected before updating. `learning_rate`: how big each nudge is. `beta`: a bonus for trying varied moves (exploration), which stops the AI getting stuck on one habit. `epsilon`: the PPO limit on change. `gamma 0.99`: how much future reward counts (close to 1 = it plans ahead). `hidden_units 128, num_layers 2`: the network's size. `max_steps`: when to stop. `bot_type 0 to 3`: a random bot is chosen each round (random, advance, retreat), so the AI cannot memorise one of them.

- *What it does:* starts the trainer. Each round the game picks one of the three training bots at random (random, advance, retreat) through the `bot_type` setting, so the agent does not memorise one bot.
- *You should see:* a Unity logo in ASCII and the line `Start training by pressing the Play button in the Unity Editor`. **Now go to [Unity] and press Play.** Lines like `Step: 10000. Time Elapsed: ... Mean Reward: ...` start printing.
- *Watch it learn:* open a second **[Anaconda Prompt]** (activate the env), then:
  ```
  cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\opponent"
  python -m tensorboard.main --logdir results
  ```
  and open the address it prints. **Environment/Cumulative Reward** should climb. A reward near +1 or above means it mostly wins; around -1 means it mostly loses.
- It will probably take **an hour or more**, and I cannot predict exactly. Leave the laptop plugged in with sleep turned off. Stop with `Ctrl+C` in the Anaconda Prompt (the model is saved). To continue later, run the same command with `--resume` added.
- Your outline says "until it wins consistently". Define that in numbers once, for example "wins at least 70 percent of rounds against each bot", and test it in 5.5.
- The trained policy lands in `results\baseline1\ShadowBoxer.onnx`. Save the training curve screenshot for the report ("Record the score curve").

If the reward never rises after about 300k steps, paste me a TensorBoard screenshot and the first 30 lines of the output. The reward shaping is the first thing I would adjust.

### 5.3 Self-play with the bots kept in the pool [Unity, then Anaconda Prompt]
**[Unity]**
1. `Fighter_A`'s ShadowAgent: untick **Randomise Bots**, set **Bot Mix** `0.25` (a quarter of rounds the opponent is a scripted bot, which keeps the bots in the pool). On its Behavior Parameters set **Team Id** `0`.
2. `Fighter_B`: Add Component **ShadowAgent** (**Me** = `Fighter_B`, **Randomise Bots** unticked, **Bot Mix** 0). Add **Behavior Parameters** with the **same settings as A** (Behavior Name `ShadowBoxer`, 24, 1 branch of 16, Default) but **Team Id** `1`. Add **Decision Requester** (Period 5, Take Actions Between Decisions unticked).

**[Anaconda Prompt]**
```
mlagents-learn shadowbox_selfplay.yaml --run-id=selfplay1 --initialize-from=baseline1 --time-scale=20
```
Press Play in Unity when asked.
- *What it does:* starts from the baseline policy and trains it against frozen older copies of itself (`window`, `swap_steps`, `save_steps`, `play_against_latest_model_ratio` are in the yaml).
- *Track ELO:* in TensorBoard, **Self-play/ELO**. A rising ELO is the evidence that self-play helps. Screenshot it.
- **Honest limitation to put in the report:** when a round uses a scripted bot, the bot's side still receives rewards. That adds some noise to the team that happens to be learning. Say it in one sentence.
- Pick your teacher: whichever of `baseline1` or `selfplay1` wins more against the three bots in 5.5. Both ONNX files are in their `results\...` folders.

### 5.4 Add the two held-out bots [Unity]
`Fighter.cs` already contains two extra bots, **BotTurtle** (blocks and counters) and **BotFlurry** (rushes in and spams hooks and uppercuts). They are used only to tune the OOD monitor and are **never trained against** (the yaml only samples bots 0 to 2). Nothing to do except know they exist.

### 5.5 Set the game up for Python control and measure the teacher [Unity, then Anaconda Prompt]
For all the Python scripts below, the game must be in the **single-agent** layout:
**[Unity]** `Fighter_B`: untick (disable) its ShadowAgent, Behavior Parameters and Decision Requester. `Fighter_A`: **Randomise Bots** ticked, **Bot Mix** 0.

**[Anaconda Prompt]**
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\opponent"
python eval_policy.py --kind mlagents --model results\baseline1\ShadowBoxer.onnx --bots 0 1 2 --episodes 40
```
- *What it does:* connects to Unity and plays 40 full rounds against each bot with the trained policy.
- *You should see:* `waiting: press PLAY in Unity now ...`. Press Play. Then three lines: win rate and mean health difference for each bot. It also prints the ONNX input and output names. **If it errors about `discrete_actions`, paste me that printout** (the names can differ between versions).
- Run it again with `results\selfplay1\ShadowBoxer.onnx`. Keep the better one as `TEACHER`.

### 5.6 Distill and quantize [Anaconda Prompt]

> **Learn: why is 100% agreement impossible?** The ML-Agents teacher *samples* its move from probabilities, so it may pick a different move in the same state on two tries. The student learns the most likely choice. 80% or more is healthy. What really matters is the **win rate** (step 3): does the small INT8 student still beat the bots?
1. Record what the teacher does, against the three training bots:
   ```
   python collect.py --teacher results\selfplay1\ShadowBoxer.onnx --bots 0 1 2 --episodes 80 --out data\policy_data.npz
   ```
   (use your better teacher's path). Press Play when asked. *What it does:* saves every game state the teacher saw and the move it picked. That is the teacher's "textbook".
2. Train the small student and quantize it:
   ```
   python distill_policy.py
   ```
   - *What it does:* trains a tiny MLP (24 → 64 → 64 → 16) to copy the teacher's moves, then makes three versions: `policy_fp32.onnx`, `policy_ptq_int8.onnx` (PTQ), `policy_qat_int8.onnx` (QAT). Prints how often each picks the same move as the teacher, plus size and laptop latency.
   - *Check:* agreement of about 0.8 or more is a good sign (the teacher samples randomly, so 100 percent is not possible).
3. **Win rate before and after quantization** (this is the number your outline asks for):
   ```
   python eval_policy.py --kind logits --model models\policy_fp32.onnx --bots 0 1 2 --episodes 40
   python eval_policy.py --kind logits --model models\policy_ptq_int8.onnx --bots 0 1 2 --episodes 40
   python eval_policy.py --kind logits --model models\policy_qat_int8.onnx --bots 0 1 2 --episodes 40
   ```
   Put teacher, FP32 student, PTQ, QAT win rates in one table. If the student is much weaker than the teacher, collect more data (`--episodes 200`) and distill again.
4. **Your own quantizer check.** The pose quantizer already did the NumPy cross-check for the classifier. For the policy, tell me and I will write the same check for the MLP (about 20 lines).

### 5.7 The OOD monitor [Anaconda Prompt]
1. Record the **held-out bots**:
   ```
   python collect.py --teacher results\selfplay1\ShadowBoxer.onnx --bots 3 4 --episodes 40 --out data\heldout.npz
   ```
> **Learn: how the monitor works.** Imagine every training game state as a dot in 24-dimensional space. The dots form a cloud. A new state is *in distribution* if it falls inside the cloud, and *out of distribution* if it is far outside. **Mahalanobis distance** measures "how many typical spreads from the middle of the cloud", and it correctly accounts for numbers that move together (for example, health and stamina), which plain distance does not. One state can be noisy, so we smooth the score with an **exponential moving average** and, once it fires, hold the fallback for about 2 seconds. **Threshold:** pick the value where only 5% of training-like states trigger a false alarm (`--fpr 0.05`). **Held-out bots** (turtle and flurry) behave differently from training bots, so they play the part of "an unusual human" during tuning. **AUROC** is a 0 to 1 score for how well the score separates normal from unusual (0.5 = no better than a coin flip, 1 = perfect).

2. Fit and tune:
   ```
   python ood.py --train data\policy_data.npz --heldout data\heldout.npz --fpr 0.05
   ```
   - *What it does:* learns the average and spread of game states seen against the training bots. The monitor's score is how far a current state is from that (Mahalanobis distance), smoothed over time. The threshold is set so it falsely fires on about 5 percent of training-like states, and it reports how often it fires on the held-out bots. It saves `models\ood.json` and `results\ood_hist.png`.
   - *You should see:* `... fires on held-out bots 0.xx ... AUROC 0.xx`. Higher fire rate on held-out bots than on training-like states is the whole idea. If they are about equal, the monitor is not telling them apart: try `--fpr 0.1` or tell me and we try a different feature.
3. The scripted guard policy is `fallback.py` (block when threatened, step back when too close, jab only when adjacent), as in your outline.

### 5.8 Move it to the Pi and measure [Anaconda Prompt, then Pi SSH]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox"
scp opponent\models\policy_fp32.onnx opponent\models\policy_ptq_int8.onnx opponent\models\policy_qat_int8.onnx opponent\models\ood.json karamh5@karamh5.local:~/shadowbox/pi/models/
```
**[Pi SSH]** (look up and cite the idle and full-load watts for a Pi 4 first; the two numbers below are placeholders for the flags, replace them with your cited values)
```
cd ~/shadowbox/pi
python bench_policy_pi.py --models models/policy_fp32.onnx models/policy_ptq_int8.onnx models/policy_qat_int8.onnx --ood models/ood.json --idle-w IDLE --full-w FULL
```
- *What it does:* times one decision on the Pi for each model and for the OOD monitor, and prints size and an estimated energy per decision. It saves `bench_policy_pi.json`.

### 5.9 Human test (fallback on versus off) — do this after Part 6.1 to 6.3
This needs the Pi running the opponent over UDP, so it is the last item of Part 6. See 6.6.

**Check yourself (Part 5)**
1. What is the difference between an observation, an action and a reward? [Observation: what the agent sees. Action: what it does. Reward: the score telling it how well that went.]
2. Why do we train against several bots and then self-play? [One bot teaches one trick. Many bots and past copies of itself make a more general player.]
3. What does the OOD monitor protect against, and what does it do when it fires? [The policy acting badly in situations unlike its training. It switches to the scripted guard policy.]

### Part 5 is done when
- [ ] Baseline PPO curve saved, and it wins consistently against the 3 bots
- [ ] Self-play run with ELO screenshot
- [ ] Student MLP, PTQ and QAT with a win-rate table against the teacher
- [ ] Pi latency, size and estimated energy per decision
- [ ] OOD monitor tuned on held-out bots, with the fire-rate numbers
- [ ] Human test done (6.6)

### Save to Git [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI"
git add shadowbox
git status
git commit -m "shadowbox: PPO opponent, self-play, distilled INT8 policy, OOD monitor"
git push origin main
```
`opponent\results\` (the ML-Agents run folders) is git-ignored. Copy the final `.onnx` you want to keep into `opponent\models\` first.

---

## Part 6. Put it together (laptop game + Pi brain over UDP)

Goal: you shadowbox in front of the Pi's camera. The Pi turns your body into moves and sends them to the laptop. The laptop runs Unity and sends the opponent's game state to the Pi, which answers with the opponent's move.

```
Pi camera → MediaPipe → punch classifier → rules ──UDP 5005──► Unity (moves boxer A)
Unity (opponent's 24-number state) ──UDP 5006──► Pi (INT8 policy + OOD monitor + fallback) ──UDP 5005──► Unity (moves boxer B)
```
Both directions use ports you already tested (5005 and 5006 on your network: laptop 192.168.1.212, Pi 192.168.1.83).

### Learn first: how two computers play one game

**UDP and ports.** The Pi and the laptop send small text messages to each other over your home network. Each message goes to an *IP address* (which computer) and a *port* (which program on it). UDP just fires the message with no handshake and no resend. If one is lost, the next one arrives 0.1 s later and is fresher anyway. TCP would wait and resend old data, which is worse for a live game. Here: Pi to laptop on port 5005, laptop to Pi on port 5006.

**JSON.** The text format the messages use, for example `{"seq": 12, "s": [0.9, 0.5, ...]}`. Both Python and Unity can read it.

**Round-trip time (RTT).** The time from the laptop sending the game state to the reply arriving back. Each message carries a sequence number `seq` so Unity can match a reply to its send and time it.

**Threads.** A thread is a second "line of work" inside one program. On the Pi, one thread waits for game states and answers immediately, while the main thread loops over the camera. Without threads the answer would wait for the next camera frame (about 0.1 s).

**Why 10 decisions a second?** The AI trained with a decision every 0.1 s, so the live game must give it states and take moves at that rate.

**What `pi_main.py` does each camera frame**
1. Grab a picture and run MediaPipe pose.
2. Normalise the pose and keep the last 8 frames.
3. If your wrist speed just peaked, ask the classifier which punch it was. The "peak at the middle of the window" check matches how the training windows were cut.
4. Apply **rules** for everything the classifier does not label: a jab or cross with the wrist low becomes a body shot; both hands above the nose is a block; your body moving sideways or toward the camera is a step; head tilting sideways is a slip. These are simple geometry rules, not machine learning, because they are easy to explain and tune.
5. Send `{punch, move}` to Unity.

**What `PiLink.cs` does.** Listens for those messages and presses the matching "button" on boxer A. Every 0.1 s it also sends the opponent's 24 numbers to the Pi, then applies the move that comes back to boxer B.

### 6.1 Prepare the Unity scene for the live game [Unity]
1. On `Fighter_A` and `Fighter_B`: **disable** the **ShadowAgent**, **Behavior Parameters** and **Decision Requester** components (untick them). The Pi, not ML-Agents, drives the fighters now.
2. Keep **Analytic Hits** and **Fixed Step** ticked on both fighters and **Fixed Step** on `Match`. This is the physics the opponent trained in. Tick **Auto Reset** on `Match` again so rounds restart by themselves.
3. Copy `shadowbox\unity_scripts\part6\PiLink.cs` into `game\Assets\Scripts\`. Wait for the compile (no red errors).
4. GameObject, Create Empty, name `PiLink`, Add Component **PiLink**. Set **Player** = `Fighter_A`, **Opponent** = `Fighter_B`, **Pi Ip** = `192.168.1.83` (check it on the Pi with `hostname -I`, since home routers can change it). **Pilot Player From Pi** ticked.
5. **Windows firewall.** The first time you press Play with PiLink, Windows asks whether to allow Unity on the network. Tick **Private networks** and Allow. If the Pi's messages never arrive, Windows Security, Firewall, Allow an app, make sure Unity Editor is allowed on **Private**.

### 6.2 Start the Pi side [Pi SSH]
Copy the latest files first if you changed anything:
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox"
scp -r pi karamh5@karamh5.local:~/shadowbox/
```
Then on the Pi (use the speed threshold printed by `build_dataset.py`, in the file `pose\data\speed_thr.txt`):
```
source ~/.venv311/bin/activate
cd ~/shadowbox/pi
python pi_main.py --laptop 192.168.1.212 --clf models/student_distilled_ptq_int8.onnx --policy models/policy_ptq_int8.onnx --ood models/ood.json --speed-thr 0.15 --fallback auto --tag demo
```
- *What it does:* starts the camera loop and the opponent responder. It waits 3 seconds to learn your **home position**, so **stand in your guard, centred, about where you recorded**, until it prints `home position set`.
- *You should see:* `home position set: x=..., shoulder width=...` and then nothing until you move.

### 6.3 Start the game [Unity]
Press **Play**. You should see a line at the top-left: `Pi RTT x ms | fallback off | OOD score y`. The opponent moves by itself within a second. Throw a punch: the Pi prints `punch 5 (p=0.87, wrist y=...)` and boxer A throws it.

### 6.4 Tune the rules (this is where the time goes)
The classifier only labels the punch. These **rules are starting values** and need tuning against your body and your room. Change them on the Pi command line, one at a time.

| What feels wrong | What it is | Change |
|---|---|---|
| Punches never fire | speed threshold too high | lower `--speed-thr` (try 0.10). Also lower `--min-prob` (0.5) |
| Fires on every wiggle | too low | raise `--speed-thr` |
| Jabs show up as body shots (or never) | wrist height cut-off. The printout shows `wrist y`. Head punches are small or negative, body punches larger | set `--body-y` between your two typical values |
| Boxer walks when you do not | your sway counts as movement | raise `--step-x` (0.15) and `--step-z` (0.20) |
| Boxer steps the wrong way | camera not mirrored, your left is image right | add `--mirror` |
| Block never triggers or always triggers | both hands above the nose | change `--block-y` (more negative = hands must be higher) |
| Slips fire when you tilt slightly | head sideways cut-off | raise `--slip-x` |

Stop with `Ctrl+C` on the Pi, rerun with the changed flag. The same camera position and distance you recorded at gives the best accuracy.

### 6.5 Measure the round-trip time and log a workout
- **Round trip.** `game\rtt_log.csv` is written by Unity (one row per game state sent). After a few minutes of play:
  ```
  cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\opponent"
  python analyze.py rtt ..\game\rtt_log.csv
  ```
  It prints median, mean, 95th percentile and max, in milliseconds. This is the time from the laptop sending a state to the Pi's answer arriving back, including the policy compute on the Pi.
- **Workout log.** The Pi writes `workout_log_demo.csv` (one row per detected punch). Copy it to the laptop and:
  ```
  python analyze.py workout workout_log_demo.csv
  ```
  It prints punches per minute and the punch mix.

### 6.6 The human test: fallback on versus off [Unity, Pi SSH, Anaconda Prompt]
This is your research question: does the OOD monitor notice a human, and does the fallback save points?

**Setup in Unity:** on `PiLink` untick **Pilot Player From Pi**. `Fighter_A` is now the Xbox controller (or keyboard). Plug the controller in and make sure it works in Play.

**Run each condition, 10 or more rounds each, alternating so tiredness does not bias one side:**
1. **Fallback ON.** On `Match` set **Tag** = `human_fb_on`. On the Pi:
   ```
   python pi_main.py --laptop 192.168.1.212 --policy models/policy_ptq_int8.onnx --ood models/ood.json --fallback auto --tag human_fb_on
   ```
   Press Play, play 10 or more rounds, stop Play, `Ctrl+C` the Pi.
2. **Fallback OFF.** `Match` **Tag** = `human_fb_off`. On the Pi use the same command with `--fallback off --tag human_fb_off`. (The monitor still scores and logs, but never takes control.)
3. **Bots through the same path** (to compare how often the monitor fires on bots versus on you). On `PiLink` set **Player When Not Pi** to `BotAdvance` (then `BotRandom`, `BotRetreat`), `Match` **Tag** = `bot_advance` and so on. Run the Pi with `--fallback off --tag bot_advance` and play 10 rounds without touching the controller. You can also run the two held-out bots (`BotTurtle`, `BotFlurry`).

Copy the logs to the laptop, then:
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI\shadowbox\opponent"
scp karamh5@karamh5.local:~/shadowbox/pi/pi_opponent_log_*.csv .
python analyze.py human ..\game\match_log.csv pi_opponent_log_human_fb_on.csv pi_opponent_log_human_fb_off.csv pi_opponent_log_bot_advance.csv
```
- *You should see:* per condition: number of rounds, win rates, mean points (your health minus the AI's), hits landed; and for each Pi log, the percent of decisions on which the monitor fired.
- *Compare:* (a) mean points with fallback on versus off, (b) how often the monitor fires on you versus on bots. Report the result whichever way it goes; a null result is still an answer. With about 10 rounds per condition the numbers are noisy, so say so and report the spread rather than a single average.

### 6.7 Record the demo
- Windows: **Win + Alt + R** (Xbox Game Bar) records the Unity Game window. Also film yourself with a phone beside the screen, or record the Pi's camera feed with `--show`.
- 3-minute storyboard: (1) 20 s the setup (camera, Pi, laptop) (2) 40 s you boxing and the boxer copying you (3) 40 s the opponent, the OOD score going up when you act oddly, fallback turning ON (4) 40 s the numbers: accuracy vs latency plot, win-rate table, RTT (5) 30 s fallback on vs off result (6) 10 s what you would do next.

### 6.8 Save to Git [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI"
git add shadowbox
git status
git commit -m "shadowbox: Pi to Unity UDP link, live demo, human test results"
git push origin main
```

**Check yourself (Part 6)**
1. Why UDP and not TCP? [Old data is useless in a live game. UDP is faster and the next message replaces any lost one.]
2. Why does the Pi answer from a separate thread? [So replies are immediate and not delayed by the camera loop.]
3. Why are the block, step and slip detections rules and not a model? [They are simple geometry, easy to tune and explain, and the classifier has no classes for them.]

### Part 6 is done when
- [ ] You can box and the opponent answers in real time
- [ ] RTT median and 95th percentile measured
- [ ] Human-test table (fallback on/off, human vs bots) in hand
- [ ] Demo video recorded
- [ ] Workout log produced

---

## Part 7. Submit

I do **not** know your SHADOWBOX deadlines or exact report formats, so check Canvas and the course page. From your outline each project needs: **report, 3-minute video, repo with README, GenAI declaration.** The CMPE 401 report is in IEEE format (Introduction, Related Work, Methods, Results, Conclusion).

### Learn first: what a report is for
A report is not a diary of what you did. It argues one thing: **here is a question, here is how I tested it, here is what I found, here is how far you should trust it.** Each section has a job.
- **Introduction**: the problem and your question (can a small quantized model read punches on a Pi? does an OOD fallback help against humans?).
- **Related work**: what other people already did, so your contribution is clear.
- **Methods**: enough detail that someone could repeat it (data, models, settings, hardware).
- **Results**: numbers and figures, no opinions. Every claim points to a table or a plot.
- **Conclusion**: what you learned, what you could not show, what comes next.
A **baseline** (the plain unquantized model, the plain PPO) is the thing every improvement is compared with. **Limitations** (one person, one room, few rounds) make the report more credible, not weaker.

### 7.1 Order of work
1. Finish all results first (Parts 4 to 6). Do not write results before the numbers exist.
2. Put the numbers in the tables below.
3. Write both reports, then the video, then the README, then the GenAI declaration.

### 7.2 Numbers to have in hand
**ENGR 418 (punch reader)**
| Item | Where it comes from |
|---|---|
| Dataset size, classes, sessions, split by session | `build_dataset.py` printout |
| Teacher and student accuracy, per-class F1, confusion matrix | `train.py`, `results\confusion_*.png` |
| Distillation gain (student alone vs distilled) | `results\results.csv` |
| PTQ, QAT, own NumPy (8-bit, simulated 4-bit), ONNX Runtime, TFLite | `results\results.csv`, `own_quant.py` |
| Pose time vs classifier time on the Pi, FPS, size, energy estimate | `bench_pi.py` |
| One accuracy-vs-latency (and energy) plot, and the "pose dominates" paragraph | `plot_results.py` |

**CMPE 401 (opponent)**
| Item | Where it comes from |
|---|---|
| PPO score curve, self-play ELO | TensorBoard screenshots |
| Win rate: teacher, FP32 student, PTQ, QAT vs each bot | `eval_policy.py` |
| Pi decision latency, size, estimated energy | `bench_policy_pi.py` |
| OOD monitor: false-alarm rate, fire rate on held-out bots, AUROC, histogram | `ood.py`, `results\ood_hist.png` |
| Human test: points with fallback on/off; monitor fire rate on humans vs bots | `analyze.py human` |
| Round-trip time | `analyze.py rtt` |

### 7.3 Report skeleton (both)
Introduction (what and why, the research question) · Related work (cite what you actually read: BoxingVI, MediaPipe Pose, ML-Agents PPO and self-play, the quantization sources in your outline) · Methods (pipeline, data, model, quantization, hardware) · Results (the tables above, one figure per claim) · Conclusion (what worked, what did not, limits). Use the IEEE conference template from Overleaf for the CMPE 401 report.

State limits plainly: single user, one room, a handful of rounds in the human test, energy is a software estimate that mostly mirrors latency, pose normalization removes distance so depth punches are hard to see from a front camera, and the "bots stay in the self-play pool" noise from 5.3.

### 7.4 GenAI declaration
Write it yourself and keep it accurate. What I can tell you from this project: Claude helped write and debug the Unity C# scripts, the Python training, quantization and Pi scripts, and the guides; you ran everything, recorded the data, trained the models and measured the results; you read and understood the code and numbers before reporting them. Check the course's wording for what it requires you to list (tools, versions, which parts, how you verified). If you want, I will turn your notes into the declaration text.

**Check yourself (Part 7)**
1. Why write the report after the results exist? [So claims are backed by real numbers and you do not write what you hoped to find.]
2. Why list limitations? [Readers trust results more when the limits are stated honestly.]

### 7.5 Final repo check [Anaconda Prompt]
```
cd "C:\Users\Karam Hammouda\zero-to-hero-AI"
git status
git log --oneline -8
```
- Working tree clean and one commit per project. Open GitHub and check `shadowbox` shows `README.md` with: what it is, the diagram from Part 6, how to run each part, results table, the Mixamo search terms, the hardware list, and the dataset licence note.
- Then send Erik the Dec 20 package: repos, reports, video.

---

## Appendix. If something breaks

| Symptom | First thing to try |
|---|---|
| `pip` complains about NumPy | Add `"numpy==1.23.5"` to the install command (laptop) or `"numpy<2"` (Pi) |
| `record.py`: window never opens / black | `--cam 1`, close other apps using the camera |
| Many "no body found" frames | Move back, add light, wear a contrasting shirt |
| Test accuracy much lower than train | Different lighting or distance between sessions. Record more varied sessions and keep the camera position fixed |
| `mlagents-learn` stuck on "Listening on port 5004" | Press Play in Unity. Stop other Unity or Python instances first |
| Unity says "Couldn't connect to trainer" | Behavior Type must be `Default`, not `Inactive`. Behavior Name must be `ShadowBoxer`. Python and Unity package versions must pair |
| Python scripts hang at "waiting: press PLAY" | Press Play in Unity. If it times out, close Unity's Game, restart both |
| Opponent does not move in Part 6 | Wrong `Pi Ip`; firewall; Pi script not running; check `Pi RTT` text. On the Pi `hostname -I` |
| Pi `pi_main.py` ModuleNotFound | Copy all of `pi\*.py` (`features.py`, `fallback.py`, `ood_runtime.py`) |
| Anything red in Unity | Paste the first red line, its file name and line number |
