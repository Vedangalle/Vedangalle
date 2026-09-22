<div align="center">

# Vedang Alle

*Physical Intelligence.*

[Work](#sota-in-progress) &nbsp;&middot;&nbsp; [Upstream](#upstream-engineering) &nbsp;&middot;&nbsp; [Notes](#working-notes) &nbsp;&middot;&nbsp; [LinkedIn](https://www.linkedin.com/in/vedangalle) &nbsp;&middot;&nbsp; [Email](mailto:allevedang@gmail.com)

</div>

<br>

I work on systems where the simulator can be convincing and still wrong. Contact changes, motors lag, and a solver can return a plausible answer to the wrong problem. I build controls, simulation, and evaluation tools that expose those gaps and leave experiments someone else can replay.

I study aerospace engineering at Arizona State University and do robotics research at IRIS Lab.

## SOTA, in progress.

**01 / Contact and control · IRIS Lab**

Built the three-drone MuJoCo execution and control layer beneath team-owned contact-aware MPC. My current ComFree-Sim work explores non-associated friction, multiworld contact solving, and batched NVIDIA Warp kernels. This is simulation research, not flight evidence.

**02 / Model fidelity · [ATLAS Controls Lab](https://github.com/Vedangalle/atlas-controls-lab)**

A reproducible quadrotor laboratory with geometric control, MPC, inertial estimation, CBF-QP safety, and replayable experiments. Its evidence is simulation-only; measured vehicle data remains the next gate.

**03 / Robot evaluation · [Inspect Robots Analysis](https://github.com/Vedangalle/inspect-robots-analysis) / [Verifier](https://github.com/Vedangalle/inspect-robots-verifier)**

Tools for comparing physical-AI runs and checking visual trajectory evidence without hiding uncertainty, missing observations, or failures.

## Upstream engineering

- **[MuJoCo](https://github.com/google-deepmind/mujoco)**: Corrected [spring-damper regime scaling](https://github.com/google-deepmind/mujoco/pull/3522) and [overdamped roots](https://github.com/google-deepmind/mujoco/pull/3552); built the [iPhone-capable WebAssembly path](https://github.com/google-deepmind/mujoco/pull/3529) for MuJoCo Live. All three changes are merged upstream.
- **[RoboCurve / Inspect Robots](https://github.com/robocurve/inspect-robots)**: Added [time-based task horizons](https://github.com/robocurve/inspect-robots/pull/161), [post-action frame persistence](https://github.com/robocurve/inspect-robots/pull/209), and the [pre/post frame evidence contract](https://github.com/robocurve/inspect-robots/pull/405). Each is merged upstream.

## Working notes

> When the model and the machine disagree, what evidence tells us why?

That question keeps pulling me toward contact mechanics, system identification, instrumented tests, failure semantics, and software that makes a result inspectable.

`Python` &nbsp; `C++` &nbsp; `MuJoCo` &nbsp; `Warp` &nbsp; `JAX / MJX` &nbsp; `CasADi / IPOPT` &nbsp; `MATLAB / Simulink`

<br>

<sub>I also build smaller, more human things. [Lovebird](https://github.com/Vedangalle/lovebird) is one of them.</sub>
