<p align="center">
  <a href="https://www.makermods.ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/makermods-lockup-white.svg" />
      <img src="assets/makermods-lockup-black.svg" alt="MakerMods" width="420" />
    </picture>
  </a>
</p>

<p align="center">
  <b>Physical AI infrastructure.</b><br />
  Robot arms you can text, talk to, or teach by hand, and the open hardware and software around them.
</p>

<p align="center">
  <a href="https://www.makermods.ai/">Website</a> ·
  <a href="https://playground.makermods.ai">Playground</a> ·
  <a href="https://docs.makermods.ai/maker-arm/assembly/">Docs</a> ·
  <a href="https://discord.gg/HpXj3ynhhF">Discord</a>
</p>

---

This repository is the map of everything MakerMods publishes. It holds no code of its own: each
folder below is a git submodule that points at the repository where the work happens.

## What MakerMods makes

| Product | What it is |
|---|---|
| **Maker Arm** | Six arm joints and a gripper. RobStride actuators in a 3D-printed frame that is made to be revised. 1.5 kg payload. Comes as a kit or assembled. |
| **Metal Arm** | Six-axis arm in machined aluminum. Damiao actuators, 3 kg payload, ±0.1 mm repeatability. Arrives assembled and calibrated. |
| **XLeRobot, upgraded** | A redesigned structure for the XLeRobot bimanual mobile robot, built with its original author. |
| **MakerMods Lab** | One browser tab for policy development: calibrate, teleoperate, record, train, deploy and evaluate. |
| **MakerMods Playground** | Give an arm a task in plain language and run Dream-1 by Dream Labs, in the simulator or on your own arm. |

## Who builds on our arms

<p align="center"><sub><b>FRONTIER AI LABS</b></sub></p>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/openai-dark.png" /><img src="assets/customers/openai-light.png" alt="OpenAI" height="27" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/ami-labs-dark.png" /><img src="assets/customers/ami-labs-light.png" alt="AMI Labs" height="38" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/dream-labs-dark.png" /><img src="assets/customers/dream-labs-light.png" alt="Dream Labs" height="21" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/hugging-face-dark.png" /><img src="assets/customers/hugging-face-light.png" alt="Hugging Face" height="26" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/nvidia-dark.png" /><img src="assets/customers/nvidia-light.png" alt="NVIDIA" height="23" align="middle" /></picture>
</p>

<p align="center"><sub><b>ROBOTICS AND AI COMPANIES</b></sub></p>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/dimensional-dark.png" /><img src="assets/customers/dimensional-light.png" alt="Dimensional" height="31" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/state-machines-dark.png" /><img src="assets/customers/state-machines-light.png" alt="State Machines" height="23" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/caldera-dark.png" /><img src="assets/customers/caldera-light.png" alt="Caldera" height="23" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/intuition-dark.png" /><img src="assets/customers/intuition-light.png" alt="Intuition" height="23" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/robocurve-dark.png" /><img src="assets/customers/robocurve-light.png" alt="Robocurve" height="22" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/livekit-dark.png" /><img src="assets/customers/livekit-light.png" alt="LiveKit" height="21" align="middle" /></picture>
</p>

<p align="center"><sub><b>UNIVERSITIES</b></sub></p>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/purdue-dark.png" /><img src="assets/customers/purdue-light.png" alt="Purdue University" height="31" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/texas-am-dark.png" /><img src="assets/customers/texas-am-light.png" alt="Texas A&amp;M University" height="28" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/rit-dark.png" /><img src="assets/customers/rit-light.png" alt="RIT" height="26" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/indiana-dark.png" /><img src="assets/customers/indiana-light.png" alt="Indiana University" height="34" align="middle" /></picture>
&nbsp;&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/customers/georgia-tech-dark.png" /><img src="assets/customers/georgia-tech-light.png" alt="Georgia Tech" height="27" align="middle" /></picture>
</p>

<p align="center"><sub><b>BACKED BY</b></sub></p>
<p align="center">
  <a href="https://f.inc"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/founders-inc-dark.png" /><img src="assets/founders-inc-light.png" alt="" height="32" align="middle" /></picture></a>
  &nbsp;
  <a href="https://f.inc"><b>Founders, Inc.</b></a>
</p>

## What is in here

### Hardware

| Folder | Repository | What it is |
|---|---|---|
| [`hardware/maker-arm`](hardware/maker-arm) | [maker-arm-hardware](https://github.com/makermods-robotics/maker-arm-hardware) | CAD for the Maker Arm: the full assembly and one STEP file per part, plus a URDF |
| [`hardware/metal-arm`](hardware/metal-arm) | [metal-hardware](https://github.com/makermods-robotics/metal-hardware) | Assembly guide for the Metal Arm |
| [`hardware/xlerobot`](hardware/xlerobot) | [MakerMods-XLeRobot](https://github.com/makermods-robotics/MakerMods-XLeRobot) | CAD, STEP files and a print-tested `.3mf` for the upgraded XLeRobot |

### SDKs

| Folder | Repository | What it is |
|---|---|---|
| [`sdk/python/maker-arm`](sdk/python/maker-arm) | [maker-arm-sdk](https://github.com/makermods-robotics/maker-arm-sdk) | Python SDK and command-line tool for the Maker Arm, over CAN from Linux, macOS or Windows |
| [`sdk/python/metal-arm`](sdk/python/metal-arm) | [metal-arm-sdk](https://github.com/makermods-robotics/metal-arm-sdk) | Python SDK and command-line tool for the Metal Arm, with the same API and commands |
| [`sdk/typescript/arms`](sdk/typescript/arms) | [makermods-arm-ts](https://github.com/makermods-robotics/makermods-arm-ts) | TypeScript SDKs for the Metal Arm, Maker Arm and SO-101, from the browser (WebUSB, Web Serial) and Node |
| [`sdk/typescript/dreamlabs`](sdk/typescript/dreamlabs) | [dream-typescript-client](https://github.com/makermods-robotics/dream-typescript-client) | `@makermods/dreamlabs`: TypeScript SDK for Dream Labs' Dream API |

### Integrations

| Folder | Repository | What it is |
|---|---|---|
| [`integrations/dream1-playground`](integrations/dream1-playground) | [makermods-playground-python](https://github.com/makermods-robotics/makermods-playground-python) | Run Dream Labs' Dream-1 policies on Metal and Maker arms: SDK, CLI and a local web page |
| [`integrations/llm-harness`](integrations/llm-harness) | [makermods-llm-harness](https://github.com/makermods-robotics/makermods-llm-harness) | Let a coding agent drive a MakerMods arm, on real hardware or in a simulator |
| [`integrations/lerobot`](integrations/lerobot) | [lerobot-MakerMods](https://github.com/makermods-robotics/lerobot-MakerMods) | Fork of Hugging Face LeRobot with MakerMods robot support |
| [`integrations/ros2`](integrations/ros2) | [metal-python-ros](https://github.com/makermods-robotics/metal-python-ros) | Python SDK and ROS 2 Humble driver stack for the Metal Arm |
| [`integrations/ros2-data-collection`](integrations/ros2-data-collection) | [metal-data-collection](https://github.com/makermods-robotics/metal-data-collection) | Record Metal Arm demonstrations from ROS 2 topics into HDF5 episodes |

### Apps

| Folder | Repository | What it is |
|---|---|---|
| [`apps/makermods-lab`](apps/makermods-lab) | [makermodslab](https://github.com/makermods-robotics/makermodslab) | MakerMods Lab: a web UI for policy development on the Maker Arm, Metal Arm, SO-101 and every robot in LeRobot |
| [`apps/lerobot-ui`](apps/lerobot-ui) | [MakerMods-App](https://github.com/makermods-robotics/MakerMods-App) | Web UI for LeRobot SO-101 bimanual arms: teleoperation, calibration and data recording |

## Where to start

- **You have a Maker Arm or a Metal Arm.** Install its Python SDK from `sdk/python/`, then run
  `maker-arm doctor` or `metal-arm doctor`.
- **You want to prompt an arm in plain language.** Open the
  [Playground](https://playground.makermods.ai) in a browser, or run
  `integrations/dream1-playground` on your own machine.
- **You want to train your own policy.** Use `apps/makermods-lab`.
- **You are building a web app.** Use the packages in `sdk/typescript/`.
- **You want a coding agent to run the arm.** Use `integrations/llm-harness`.
- **You want to build or modify the hardware.** The files are in `hardware/`.

## Getting the code

Clone everything:

```bash
git clone --recurse-submodules https://github.com/makermods-robotics/makermods.git
```

Some of the repositories are large (the LeRobot fork, MakerMods Lab and the XLeRobot CAD are each
over 100 MB). To fetch only the parts you need:

```bash
git clone https://github.com/makermods-robotics/makermods.git
cd makermods
git submodule update --init sdk/python/maker-arm hardware/maker-arm
```

Each submodule is pinned to one commit of its repository. To move your checkout to the newest
commit of each:

```bash
git submodule update --remote
```

## Contributing

Open issues and pull requests in the repository that holds the code, not here. Each repository has
its own license; check its `LICENSE` file before you reuse anything.


## Community

Build, share and get help on [Discord](https://discord.gg/HpXj3ynhhF).
