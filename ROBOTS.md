# Humanoid Robots by Size (2026) — Real Design Specs

Categorized by actual standing height, mass, and published design characteristics. Data drawn from manufacturer sites and 2026 reviews (Humanoid Review, Robotics Center, Androids.com, Robopear). Specs vary by configuration (base vs EDU/hands).

## Micro / Small (~1.2–1.35 m, light, research/education focus)
Low payload, compact, often desktop- or lab-friendly. High DoF possible but limited strength.

| Robot | Company | Height | Mass | Key Design Notes | Arm/Payload | Status |
|-------|---------|--------|------|------------------|-------------|--------|
| Unitree G1 | Unitree | 1.32 m | ~35 kg | Low-inertia PMSM motors, optional force-control 3-finger hands (Dex3-1), depth camera + 3D LiDAR, ~2 h runtime | ~2 kg/arm | Shipping (from ~$13.5k) |
| Unitree R1 | Unitree | ~1.20 m | ~25 kg | Ultra-lightweight entry platform | Low | Shipping |
| AgiBot X2 | AgiBot | ~1.31 m | ~35 kg | Compact research form factor | ~3 kg | Shipping |
| Booster K1 | Booster | ~1.1 m | ~18 kg | Education / small-form embodied AI | ~1 kg/arm | Available |

## Medium (Human-scale ~1.65–1.75 m)
Practical height for homes and factories. Designs diverge sharply (soft-body vs rigid industrial).

| Robot | Company | Height | Mass | Key Design Notes | Payload | Status |
|-------|---------|--------|------|------------------|---------|--------|
| 1X NEO | 1X | 1.68 m (5'6") | ~30 kg | Soft lattice polymer body, tendon-drive actuators, IP68 hands / IP44 body, self-charge, Redwood AI + expert teleop, Jetson Thor compute | 25 kg carry / 18 lb arm | Shipping 2026 ($20k or sub) |
| Figure 03 | Figure AI | 1.68 m | ~60 kg | Electric, Helix AI for home tasks (laundry, dishes), navigates stairs/tight spaces | 20 kg | Pilots |
| Tesla Optimus | Tesla | ~1.73 m | ~57 kg | Custom rotary actuators + harmonic-style reducers, high-volume manufacturing focus | ~20 kg | Prototypes / internal use |
| Apptronik Apollo | Apptronik | 1.73 m | 73 kg | Platform for scalable industrial deployment, hot-swap batteries | 25 kg | Pilots |
| Agility Digit | Agility | 1.75 m | 65 kg | Industrial logistics focus, specialized tote/bin end-effectors (not general hands), 65k+ real production hours, assembled in USA | 16 kg | Production / RaaS |
| Fourier GR-1/GR-2 | Fourier | ~1.65–1.75 m | 55–58 kg | Research + industrial, higher DoF variants | Higher | Limited shipping |

## Large / Full-size (~1.80 m+)
Taller stature, higher mass or peak strength for industrial loads.

| Robot | Company | Height | Mass | Key Design Notes | Payload | Status |
|-------|---------|--------|------|------------------|---------|--------|
| Unitree H1 / H2 | Unitree | 1.80 m | 47–70 kg | Higher peak joint torques than G1, running-capable locomotion, optional dexterous hands | Higher carry (research-grade) | Shipping |
| Boston Dynamics Atlas (electric) | Boston Dynamics | ~1.90 m | ~90 kg | Continuous 360° joint rotation on many axes, extremely dynamic, 56 DoF, IP67 | 50 kg peak | Pilots |
| Sanctuary Phoenix | Sanctuary AI | ~1.70 m | ~70 kg | High-DoF hands, Carbon AI focus | 25 kg | Pilots |

### Design Reality Notes
- **Actuation**: Most production humanoids use rotary electric motors + high-ratio reducers (harmonic or planetary). 1X NEO is an outlier with tendon drives for safety/softness.
- **Hands**: Industrial robots (Digit) often use task-specific grippers. Research platforms (G1, Figure) push multi-finger dexterous hands.
- **Body**: Rigid aluminum/composite frames dominate. NEO uses soft lattice polymer for home safety.
- **Payload vs height**: Smaller platforms (G1) are mobility-first with limited arm strength. Medium/large platforms target useful work.

Sources: manufacturer published specs, Humanoid Review (2026), Robotics Center, Androids.com, Robopear (checked late 2026).
