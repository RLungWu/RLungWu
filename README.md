# Chi-Liang Wu 吳佶倞

**Trustworthy & Multimodal AI · Model Reliability and Evaluation**

I'm an M.S. student in Electrical Engineering at National Cheng Kung University, focused on **trustworthy AI and the reliability of multimodal models**. I design controlled experiments and large-scale evaluations to examine whether model outputs respond to changes in visual evidence. I also deploy language and vision models on real devices and robotic platforms.

[LinkedIn](https://www.linkedin.com/in/chi-liangwu-larry/) · [Email](mailto:liang.cl.wu@gmail.com)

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

### [PromptTrail](https://github.com/RLungWu/prompttrail)

A **terminal app for thinking through research questions and decisions** with Claude Code and Codex. Ask either assistant or both, compare their answers side by side, and keep your own notes in the same timeline.

- Keeps plain-text notes private by leaving them out of model requests.
- Includes a scripted demo that runs offline, with no accounts or API keys.
- Built with **TypeScript and Node.js**.

### [RunGuard](https://github.com/RLungWu/RunGuard)

A **regression-testing tool for ML experiments**, in early development. It compares baseline and candidate runs across seeds to judge whether a change is a real improvement, an unstable result, or a regression.

- Implemented seed-paired comparison, bootstrap confidence intervals, effect sizes, and structured evidence that flags insufficient data.
- Developed with typed Python, unit and integration tests, and GitHub Actions CI.
- Currently reads local JSON; W&B and MLflow adapters are planned.

### Independent Verifier for an AI Research Agent in Nuclear Fusion

AI agents can produce scientific answers that look plausible but are wrong. This system **separates proposing an answer from checking it**, applied to plasma equilibrium design. I built it to automate a workflow around my advisor's research requirements.

**My role:** I designed the entire system. AI coding agents (Claude and Gemini) wrote the implementation.

- **Isolated:** the agent proposes design parameters inside a container and cannot modify the verifier, which runs outside it.
- **Independently recomputed:** the verifier reruns each proposal with established physics codes at two grid resolutions. Each proposal is checked only once, and results go into a tamper-evident log.
- **Adversarially tested:** on deliberately invalid cases, some written by another AI to target weaknesses, detection rose from **19 of 51** to **49 of 52** on an expanded set after hardening. All 12 valid controls passed.
- **Status and limits:** the agent has not yet completed a full run. Most invalid cases are synthetic, so these results are not a real-world error rate, and passing does not prove the physics assumptions are correct.

## Technical Skills

- **Languages:** Python, TypeScript
- **ML & Inference:** PyTorch, vLLM, MLX, NVIDIA Jetson AGX Orin
- **Systems & Tools:** Linux, Slurm, GitHub Actions

## Education

- **National Cheng Kung University (NCKU)** — M.S., Electrical Engineering (Computer Science / Info Track) · 2025–2027 (Expected)
- **National Taiwan University (NTU)** — B.B.A., Information Management · 2020–2025
- **Norwegian School of Economics (NHH)** — Six-month exchange

## Currently Exploring

Exploring **MLX and local LLM inference on Apple Silicon**, with an emphasis on understanding inference performance and system-level behavior.
