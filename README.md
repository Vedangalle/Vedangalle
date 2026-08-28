<div align="center">

# Vedang Alle

*Physical Intelligence.*

[Work](#sota-in-progress) &nbsp;&middot;&nbsp; [Notes](#working-notes) &nbsp;&middot;&nbsp; [LinkedIn](https://www.linkedin.com/in/vedangalle) &nbsp;&middot;&nbsp; [Email](mailto:allevedang@gmail.com)

</div>

<br>

I build systems that have to survive contact with physics: controllers, simulators,
robot-evaluation infrastructure, and the evidence needed to trust them.

I study aerospace engineering at Arizona State University and work across nonlinear
control, physical AI, machine vision, state estimation, and scientific software.

## SOTA, in progress.

| | |
|---|---|
| **[ATLAS Controls Lab](https://github.com/Vedangalle/atlas-controls-lab)** | A reproducible controls and simulation-fidelity laboratory for nonlinear quadrotors: geometric control, MPC, ESKF estimation, CBF-QP safety, system identification, and exact experiment replay. |
| **[Inspect Robots Analysis](https://github.com/Vedangalle/inspect-robots-analysis)** · **[Verifier](https://github.com/Vedangalle/inspect-robots-verifier)** | Auditable physical-AI evaluation through comparability-gated statistics, hierarchical uncertainty, temporal multi-camera evidence, conservative abstention, and replayable provenance. |
| **ComFree-MPC · IRIS Lab** | Low-level MuJoCo execution, control allocation, actuator dynamics, and validation infrastructure for a three-drone contact-manipulation stack, integrated beneath team-owned CasADi/IPOPT MPC. |

## Upstream

**[MuJoCo · Google DeepMind](https://github.com/google-deepmind/mujoco/pull/3522)**

Contributed a scale-relative discriminant tolerance to `mju_springDamper`, restoring
time-unit-invariant regime selection across overdamped, critical, and underdamped
dynamics with upstream regression coverage.

## Working notes

My broader research question is simple:

> When the model and the machine disagree, what evidence tells us why?

That question keeps pulling me toward instrumented experiments, system identification,
failure semantics, held-out validation, and software that makes every claim replayable.

<br>

`Python` &nbsp; `MuJoCo` &nbsp; `JAX / MJX` &nbsp; `CasADi / IPOPT` &nbsp; `MATLAB / Simulink` &nbsp; `LabVIEW`

<br>

<sub>I also build smaller, more human things. [Lovebird](https://github.com/Vedangalle/lovebird) is one of them.</sub>
