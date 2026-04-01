# Beat Triggers & Motion Triggers — Plan

> Inspired by [@bossfireme E580: "Motion Sparks 5 (Snapshot Beat Trigger vs Motion Trigger)"](https://www.instagram.com/p/DWgmVBvCM28/)
> Song: Nadia Rose - Skwod

---

## Concept

Audio-reactive motion sparks. Two particle spawning modes that respond to music beats and user body motion, with distinct visual language for each.

> **Note:** The original by @bossfireme (duncan.fewkes) is actually built in **Unity**, not TouchDesigner. His stack: Azure Kinect (also works with Orbbec Femto) → depth reprojection to remap real-world point clouds into a virtual scene → optical flow for motion detection → motion + fluid sim buffers fed into VFX Graph GPU particles. Audio input: FFT spectrum, levels, filter, and transient detection as extra inputs to VFX particles, surface shaders, and event triggers.
>
> Our plan below adapts this for **TouchDesigner** since that's our target platform, but the Unity approach is documented here for reference.

---

## Visual Design

### Surface Shader (on user silhouette)
- **Purple fresnel outline** — shows where you are, pulses to the beat to nudge you to move to the music
- **Inner orange glow** — different color to distinguish from outline, glows only when you move
- **Particles use same orange** — visually links particles to the motion that spawns/moves them

### Key Principle
Separate color channels for beat (purple) and motion (orange) so the viewer can read cause and effect.

---

## Two Trigger Modes

### 1. Audio Snapshot Trigger (Beat Spawn)
- Beat triggers a **full body particle spawn** — burst of particles across entire silhouette
- Produces lots of non-moving, non-glowing particles that sit in space
- Subsequent motion pushes those particles around
- **Pros:**
  - More fun chaotic forms
  - Shows secondary motion better
  - More likely to "kick" particles on the beat, showing link to music
  - Captures user form/shape better
  - More variance in particle look, fills the space better
- **Cons:**
  - Could be confusing visual overkill with multiple people in front of camera
  - Weaker direct action-reaction readability

### 2. Motion Trigger (Motion-Only Spawn)
- Particles **only spawn in areas of user motion**
- Fewer total particles, but much stronger causal link between movement and visual output
- Orange glow color ties particles directly to the motion that created them
- **Pros:**
  - Cleaner, easier to read action-reaction output
  - Stronger visual causality
- **Cons:**
  - Fewer particles to get pushed around
  - Less likely to fill the space or capture full body shape

---

## TouchDesigner Network (Inferred)

### 1. Camera / Depth Input
- **Kinect Azure TOP** or **NDI In TOP** — depth + RGB feed
- **TOP to CHOP** — extract silhouette mask from depth threshold
- Likely using depth to isolate user from background (no green screen needed)

### 2. Motion Detection
- **Frame Difference TOP** — subtract current frame from previous frame to get motion delta
- **Threshold TOP** — clean up the delta into a binary motion mask
- **Blur TOP** — soften edges of motion regions for smoother particle spawning
- This motion map drives both the orange inner glow AND the motion-trigger particle spawn

### 3. Beat Detection (Audio Analysis)
- **Audio Device In CHOP** — pull in the music
- **Audio Spectrum CHOP** — FFT analysis
- **Audio Band EQ CHOP** or **Beat CHOP** — isolate kick/bass for beat onset
- **Trigger CHOP** — convert beat onset into a clean pulse (attack/decay envelope)
- This pulse drives the purple fresnel brightness AND snapshot particle burst

### 4. Surface Shader (GLSL MAT or Phong MAT)
- Applied to the user silhouette geometry (depth mesh or point cloud)
- **Purple fresnel outline:**
  - Fresnel falloff on normals → edge glow
  - Brightness modulated by beat Trigger CHOP output
  - Constant purple hue, intensity pulses on beat
- **Inner orange glow:**
  - Motion delta map fed as a texture uniform
  - Areas with motion get orange emissive boost
  - No motion = no glow
- Likely a **GLSL TOP** or **GLSL MAT** to combine both effects in one shader

### 5. Particle System
- **Particle SOP** or **GPU Particles (Compute Shader)**
- Two spawn modes controlled by a **Switch TOP/CHOP**:

#### Mode A — Audio Snapshot Trigger
- On beat pulse → sample ALL points on silhouette mesh
- Burst-emit particles at every surface point simultaneously
- Particles spawn with zero velocity (they just sit there)
- Subsequent user motion creates a **Force CHOP/SOP** that pushes nearby particles

#### Mode B — Motion Trigger
- Continuously emit particles ONLY at points where motion delta > threshold
- Spawn rate proportional to motion intensity
- Fewer particles but direct spatial correlation to movement

### 6. Particle Forces & Physics
- **Motion vector field** — derived from frame difference, fed as a force to the particle sim
  - Could be optical flow (TOP to CHOP) for directional push, not just spawn
- **Gravity** — slight downward drift or none (floating in space)
- **Drag** — so particles slow down and settle
- **Turbulence CHOP** — subtle noise to keep things organic

### 7. Particle Rendering
- **Render TOP** with point sprites or instanced geo
- Orange emissive color matching the inner glow
- Brightness tied to velocity or age (moving = brighter, dying = dimmer)
- **Emissive clamping** — he specifically mentions taming brightness levels (E580 fix from E579)
  - Likely a **Level TOP** or **Limit CHOP** on the emissive output

### 8. Compositing
- **Composite TOP** — layer stack:
  1. Black background
  2. User silhouette with surface shader (purple outline + orange glow)
  3. Particles on top (additive blend for glow effect)
- **Bloom TOP** — post-process glow on bright areas
- **Level TOP** — final brightness/contrast pass

### Node Network Summary

```
[Kinect/Camera] ──→ [Depth Threshold] ──→ [Silhouette Mask]
                                                 ↓
                    [Frame Diff] ──→ [Motion Map] ──→ [GLSL Shader: orange glow]
                                          ↓                    ↓
[Audio In] → [Beat CHOP] → [Trigger] ──→ [GLSL Shader: purple pulse]
                    ↓                                          ↓
              [Particle SOP]  ←── spawn mode switch ←── [Motion Map]
                    ↓
              [Force from Motion Vectors]
                    ↓
              [Render TOP: orange point sprites]
                    ↓
              [Composite TOP] ←── [Silhouette + Shader Render]
                    ↓
              [Bloom] → [Level] → [Out]
```

### Key TouchDesigner Operators (Likely Used)
| Operator | Role |
|----------|------|
| Kinect Azure TOP | Depth + RGB camera input |
| Frame Difference TOP | Motion delta between frames |
| Threshold TOP | Clean motion mask |
| Audio Device In CHOP | Music input |
| Beat CHOP / Audio Band EQ | Beat isolation |
| Trigger CHOP | Clean pulse from beat onset |
| GLSL MAT / GLSL TOP | Custom fresnel + glow shader |
| Particle SOP | Particle emission + physics |
| Noise CHOP | Turbulence force |
| Composite TOP | Layer silhouette + particles |
| Bloom TOP | Post-process glow |
| Level TOP | Brightness clamping |
| Switch TOP | Toggle between trigger modes |

---

## Open Questions

1. Which trigger mode works better for multi-person scenarios?
2. Can we blend both modes (beat spawn + motion spawn) with a mix parameter?
3. What's the right emissive brightness ceiling before it washes out?
4. Particle lifetime / decay tuning — how long should beat-spawned particles linger?
5. What camera/depth sensor setup? (Kinect, webcam, depth cam)

---

## TouchDesigner vs Unity Tradeoffs

The original is built in Unity. We're going with **TouchDesigner** to start.

| | TouchDesigner | Unity |
|--|---------------|-------|
| Time to first cool result | **Way faster** | Slower |
| Audio reactivity | **Built-in (CHOPs)** | DIY |
| Depth camera setup | **One node** | Custom calibration code |
| Optical flow | **One node** | DIY compute shader |
| Max particle count | ~1M (without custom compute) | **10M+ via VFX Graph** |
| Shader authoring | Raw GLSL | **Visual (Shader Graph) + code** |
| Free resolution | 720p | **Unlimited** |
| Best for | Prototyping, performances | Polished installations at scale |

**Decision:** Start in TouchDesigner for fast iteration — audio analysis, depth camera, and optical flow are all built-in and trivial to wire up. Once we've nailed the look and behavior, we can port to Unity for higher particle counts, full resolution, and more polished output.

---

## Original Stack (Unity — by duncan.fewkes)

From the creator's own comment:

| Component | Implementation |
|-----------|---------------|
| Engine | Unity |
| Depth Camera | Azure Kinect (or Orbbec Femto) |
| Camera Calibration | Custom camera + space calibration system |
| Point Cloud | Depth reprojection — remaps real-world points into virtual scene |
| Motion Detection | Optical flow on camera inputs + select 3D objects |
| Fluid Sim | Motion + fluid buffers |
| Particles | VFX Graph (GPU particles) — fed by motion + fluid buffers |
| Audio Analysis | FFT spectrum, levels, filter, transient detection |
| Audio → Visuals | Audio inputs drive VFX particles, surface shaders, event triggers |

---

## References

- [E580 Instagram post](https://www.instagram.com/p/DWgmVBvCM28/)
- E579 (predecessor — less refined shader distinction)
- Creator: [@bossfireme / duncan.fewkes](https://www.instagram.com/bossfireme/)
- Inspiration: [@jonglissimo](https://www.instagram.com/jonglissimo)
