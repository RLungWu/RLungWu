# Chi-Liang Wu 吳佶倞

**Trustworthy & Multimodal AI · Model Reliability and Evaluation**

I'm an M.S. student in Electrical Engineering at National Cheng Kung University, focused on **trustworthy AI and the reliability of multimodal models**. I design controlled experiments and large-scale evaluations to examine whether model outputs respond to changes in visual evidence. I also deploy language and vision models on real devices and robotic platforms.

[GitHub](https://github.com/RLungWu) · [Email](mailto:liang.cl.wu@gmail.com)

## Research & Experience

### Evidence Reliability of Multimodal Pathology Report Generation Models

**National Cheng Kung University · Research · 2026–Present**

- Designed controlled interventions on whole-slide image (WSI) representations to test whether generated clinical claims follow changes in the underlying visual evidence.
- Built an end-to-end evaluation pipeline covering cohort construction, endpoint validation, controlled representation mixing, multi-seed generation, quality control, and behavioral analysis across **8,000 generated pathology reports**.
- Identified systematic diagnostic tendencies and uneven responsiveness to evidence at both the diagnosis and individual claim levels.
- Ran experiments with **PyTorch on Linux GPU workstations and a Slurm cluster**.

### VLM-based Navigation for Quadruped Robots

**Institute for Information Industry (III) · Research Intern · 2025**

- Integrated and evaluated a NaVILA-related vision-language navigation system on a physical quadruped robot in a real test environment.
- Deployed and adapted on-device inference on **NVIDIA Jetson AGX Orin** and served the pipeline with **vLLM**, addressing performance and deployment constraints.
- Explored visual-input transformations, including spatially partitioned views, that improved the model's left/right navigation signal quality.
- Established experiment tracking and reproducible runs within a larger robot-navigation inference stack.

## Selected Projects

### Autonomous Parameter-Tuning Agent for Nuclear Fusion

Developing an **AI agent for autonomous parameter tuning in nuclear fusion**.

### [RunGuard](https://github.com/RLungWu/RunGuard)

An **ML experiment regression-testing system under development**, designed to use experimental evidence to detect regressions introduced by model changes. The project aims to centralize and organize training records across W&B and MLflow.

- Own the architecture, implementation, testing, and iterative development.
- Practice production-oriented software engineering and build experience developing systems beyond research prototypes.

## Technical Focus

| Area | Technologies & Practices |
| --- | --- |
| Model Evaluation | Controlled interventions, multi-seed evaluation, quality control, model behavior analysis |
| Multimodal AI | PyTorch, WSI representations, vision-language models, pathology report generation |
| Inference & Systems | vLLM, NVIDIA Jetson AGX Orin, Linux, Slurm |
| Software Engineering | System architecture, testing, experiment tracking, reproducible workflows |

## Education

- **National Cheng Kung University (NCKU)** — M.S., Electrical Engineering (Computer Science / Info Track) · 2025–2027 (Expected)
- **National Taiwan University (NTU)** — B.B.A., Information Management · 2020–2025
- **NHH** — Six-month exchange following graduation from NTU

## Currently Exploring

Exploring **MLX and local LLM inference on Apple Silicon**, with an emphasis on understanding inference performance and system-level behavior.
