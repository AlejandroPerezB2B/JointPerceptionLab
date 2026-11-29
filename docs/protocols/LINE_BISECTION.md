# Numerical line-bisection protocol — v0.6 prototype

This implementation asks participants to estimate the numerical location of a marker on a horizontal number line. It should not be described as the validated historical line-bisection task until the original protocol has been reconciled.

<p align="left">
  <img src="docs/images/bisection line target positions.svg" width="500"
       alt="Bisection Line Task. Target positions.svg">
</p>


<img width="300" height="93" alt="bisection line target positions" src="https://github.com/user-attachments/assets/eab8803c-0994-4761-b93e-f5d98b41ddde" />

<svg font-family="-apple-system-body, ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Helvetica, &quot;Apple Color Emoji&quot;, Arial, sans-serif, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;" font-weight="400" data-d-component="svg" fill="currentColor" style="color:rgb(13, 13, 13)" viewBox="0 0 340 105" width="100%" xmlns="http://www.w3.org/2000/svg"><line x1="20" x2="20" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="24.166666666666668" x2="24.166666666666668" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="28.333333333333336" x2="28.333333333333336" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="32.5" x2="32.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="36.66666666666667" x2="36.66666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="40.83333333333333" x2="40.83333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="45" x2="45" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="49.16666666666667" x2="49.16666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="53.333333333333336" x2="53.333333333333336" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="57.5" x2="57.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="61.666666666666664" x2="61.666666666666664" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="65.83333333333334" x2="65.83333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="70" x2="70" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="74.16666666666666" x2="74.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="78.33333333333334" x2="78.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="82.5" x2="82.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="86.66666666666667" x2="86.66666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="90.83333333333333" x2="90.83333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="95" x2="95" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="99.16666666666667" x2="99.16666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="103.33333333333333" x2="103.33333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="107.5" x2="107.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="111.66666666666667" x2="111.66666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="115.83333333333333" x2="115.83333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="120" x2="120" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="124.16666666666667" x2="124.16666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="128.33333333333331" x2="128.33333333333331" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="132.5" x2="132.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="136.66666666666669" x2="136.66666666666669" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="140.83333333333331" x2="140.83333333333331" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="145" x2="145" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="149.16666666666666" x2="149.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="153.33333333333334" x2="153.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="157.5" x2="157.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="161.66666666666666" x2="161.66666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="165.83333333333334" x2="165.83333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="170" x2="170" y1="31" y2="59" stroke="#16a34a" stroke-width="2"/><line x1="174.16666666666666" x2="174.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="178.33333333333334" x2="178.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="182.5" x2="182.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="186.66666666666666" x2="186.66666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="190.83333333333334" x2="190.83333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="195" x2="195" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="199.16666666666666" x2="199.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="203.33333333333334" x2="203.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="207.5" x2="207.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="211.66666666666666" x2="211.66666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="215.83333333333334" x2="215.83333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="220" x2="220" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="224.16666666666666" x2="224.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="228.33333333333334" x2="228.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="232.5" x2="232.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="236.66666666666666" x2="236.66666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="240.83333333333334" x2="240.83333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="245" x2="245" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="249.16666666666666" x2="249.16666666666666" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="253.33333333333334" x2="253.33333333333334" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="257.5" x2="257.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="261.66666666666663" x2="261.66666666666663" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="265.83333333333337" x2="265.83333333333337" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="270" x2="270" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="274.16666666666663" x2="274.16666666666663" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="278.3333333333333" x2="278.3333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="282.5" x2="282.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="286.6666666666667" x2="286.6666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="290.8333333333333" x2="290.8333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="295" x2="295" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="299.1666666666667" x2="299.1666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="303.3333333333333" x2="303.3333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="307.5" x2="307.5" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="311.6666666666667" x2="311.6666666666667" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="315.8333333333333" x2="315.8333333333333" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="320" x2="320" y1="31" y2="59" stroke="#8495ac" stroke-width="0.8"/><line x1="20" y1="45" x2="320" y2="45" stroke="currentColor" stroke-width="1.5"/><line x1="20" x2="20" y1="60" y2="65" stroke="currentColor"/><text x="20" y="79" font-size="10" text-anchor="middle" fill="currentColor">-900</text><line x1="95" x2="95" y1="60" y2="65" stroke="currentColor"/><text x="95" y="79" font-size="10" text-anchor="middle" fill="currentColor">-450</text><line x1="170" x2="170" y1="60" y2="65" stroke="currentColor"/><text x="170" y="79" font-size="10" text-anchor="middle" fill="currentColor">0</text><line x1="245" x2="245" y1="60" y2="65" stroke="currentColor"/><text x="245" y="79" font-size="10" text-anchor="middle" fill="currentColor">+450</text><line x1="320" x2="320" y1="60" y2="65" stroke="currentColor"/><text x="320" y="79" font-size="10" text-anchor="middle" fill="currentColor">+900</text><text x="170" y="15" font-size="11" text-anchor="middle" fill="currentColor">73 possible target positions</text><text x="170" y="99" font-size="10" text-anchor="middle" fill="currentColor">Target position (recorded units)</text></svg>
**Stimulus:** black background, white horizontal line labelled −1000 and +1000; white vertical marker at a target from −900 to +900 in steps of 25 (73 levels). Line length is 1000 px on sufficiently wide displays, adjusted on narrower screens. Marker is positioned by a linear mapping from the numerical range to horizontal screen coordinates.

**Trials:** fixed practice −750, 0, +750; main 73 targets × two repetitions = 146 trials, fully shuffled with seed 20260427. The entire main sequence is the same for all sessions. No explicit break or blocked presentation.

**Response:** type signed integer −1000 to +1000, press Enter. Invalid entries prompt retry. RT from target flip to Enter. Outputs include response, signed error (response minus target) and absolute error. No feedback is given for valid responses.

**Shared:** host/client display same target sequence, respond privately; both responses are exchanged before the next trial. Either participant's Space advances both after the response barrier and locally sampled ITI. Synchronisation is TCP-based and unvalidated at the display hardware.

**Pending scientific decisions:** intended viewing distance, stimulus physical dimensions, endpoint labels, fixation, exact practice instructions, response mapping, timing and randomisation policy.

# Line Bisection Task

## Overview

Implementation of a computerized line bisection experiment designed to investigate whether performing a perceptual task alone or in the simultaneous presence of another person alters perceptual processing.

The experiment includes two experimental conditions:

1. **Individual condition**  
   Participants perform the task alone inside an isolated laboratory cubicle.

2. **Shared condition**  
   Two participants perform the exact same task simultaneously while seated side by side using interconnected laptops.

The perceptual task itself is identical across conditions. The critical manipulation concerns whether the task is performed:
- in isolation,
- or in a shared perceptual environment.

The experiment was designed to explore how commonly perceived environments may influence:
- spatial attention,
- perceptual organization,
- and potentially low-level perceptual processing.

---

# Stimuli

Participants are presented with:
- a horizontal white line,
- displayed centrally on a black background,
- intersected by a short vertical tick mark.

Participants must estimate where the tick is located along the line.

The response scale is:

```text
-1000 -------------------- 0 -------------------- +1000
```

where:
- `-1000` corresponds to the far-left end of the line,
- `0` corresponds to the exact center,
- `+1000` corresponds to the far-right end.

Participants type their estimate directly using the keyboard and confirm the response by pressing `ENTER`.

Example valid responses:

```text
-350
+420
+0
```

---

# Trial Structure

- 73 equally spaced tick positions
- ranging from `-900` to `+900`
- each repeated twice
- total: 146 trials

Two fixed pseudorandom trial orders are generated:
- one for the individual condition,
- one for the shared condition.

All participants receive exactly the same order within each condition.

---

# Timing

The task is self-paced.

Before each trial participants see:

```text
Press SPACE to start
```

Only the spacebar initiates the next trial.

After a valid response:
- a black screen appears,
- with a random inter-trial interval between 300–500 ms.

---

Participants:
- perform the same task,
- share the same temporal structure,
- but remain perceptually and behaviorally independent regarding their responses.

