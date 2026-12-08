# robotics

Humanoid robot project (Optimus-like).

## Assembly Components & Potential Problems

### Rotary Actuators / Joint Motors
- Overheating under continuous load
- Torque drop at high speeds
- Backlash and precision loss
- High power draw / low efficiency
- Durability under millions of cycles
- Scaling cost and supply chain

### Harmonic Drives / Reducers
- Wear and increasing backlash over time
- Noise and vibration
- Limited lifespan under peak torque
- Tight manufacturing tolerances required
- Heat generation in continuous use

### Structural Frame / Skeleton
- Strength-to-weight ratio tradeoffs
- Vibration and resonance issues
- Fatigue cracking at joints
- Assembly tolerance stack-up
- Material cost at volume

### Battery Pack / Power System
- Limited energy density → short runtime
- Thermal runaway / safety risk
- Weight penalty
- Slow charging
- Cycle life degradation
- Cooling system complexity

### Sensors (IMUs, Force/Torque, Cameras, Tactile)
- Drift and calibration loss
- Sensor noise and latency
- Environmental sensitivity (dust, lighting, temperature)
- High cost of high-precision units
- Data fusion complexity
- Failure modes under impact or overload

### Dexterous Hands / End Effectors
- High degrees of freedom → control difficulty
- Grip reliability on varied objects
- Finger durability and wear
- Cost and complexity of actuators in small space
- Limited payload
- Tactile sensing integration challenges

### Compute / AI Hardware
- Power consumption and heat
- Real-time latency for control loops
- Cost of capable edge AI chips
- Software-hardware integration issues
- Thermal throttling under load

### Wiring Harness / Electronics
- Connection reliability under motion/flex
- Weight and routing complexity
- EMI / signal integrity
- Single points of failure
- Assembly time and error rate

### Skin / Outer Covering
- Durability and abrasion resistance
- Waterproofing vs breathability
- Integration with tactile sensors
- Maintenance and replacement
- Aesthetic vs functional tradeoffs

### Software / Control Stack
- Locomotion stability on uneven terrain
- Manipulation success rate in unstructured environments
- Safety (collision avoidance, force limiting)
- Sim-to-real gap
- AI error rates and recovery
- OTA update reliability and rollback
