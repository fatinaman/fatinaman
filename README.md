## Fatin Aman

CSE student at BRAC University (graduating 2027). I build backend and full-stack systems, and I'm building toward machine learning and data science. I'm looking for ML/data science internships.

[LinkedIn](https://linkedin.com/in/fatin-aman-26b091421)

### Start here

- **[QueryLens](https://github.com/fatinaman/QueryLens)**: paste PostgreSQL `CREATE TABLE` statements, get an interactive ER diagram. Java/Spring Boot API, React front end, CI, deployed. This is my most complete project.
- **[PhySynth](https://github.com/fatinaman/PhySynth)**: Electron desktop app that drives Blender to produce paired, annotated synthetic physics-video datasets. Work in progress, no release yet.
- **[shongeachi](https://github.com/fatinaman/shongeachi)**: care coordination prototype for parents in Dhaka, web app with backend, English and Bangla.

### Stack

Java, Python, C/C++, TypeScript, SQL, Git, Docker.

### What I'm doing now (as of December 2026)

- **BSc thesis (ongoing, team of four, supervised): Synthetic Supervised Temporal Localization of Physics Violations in AI-Generated Video.** We generate paired physics-compliant and physics-violating clips with PyBullet (shadow/lighting, rigid-body and causality violations, with frame-level labels), then train lightweight heads on frozen video backbones (V-JEPA 2, VideoMAE2, VideoMAE-Large) to find when in a video a violation happens. In the thesis draft, VideoMAE2 features gave the best ROC-AUC (0.893, MLP head). Next: calibration, thresholds, and stitching segment predictions into continuous intervals. Code: [physgen](https://github.com/xDhruboVai/physgen) (teammate's repo, public). My commits there ([list](https://github.com/xDhruboVai/physgen/commits?author=fatinaman)) add optional LoRA adapters to the encoder fine-tuning, a script that scores real or AI-generated video files with a trained run (with tests), the 3-seed fine-tuning ablation results (test AUROC 0.85 vs 0.74 with a frozen encoder), a packer for the training subset used on Kaggle, and the execution plan for domain generalisation.
- **[BanglaKnight](https://banglaknight.github.io/) shared task (team chainsawmen, with a teammate).** BLP-2027 Shared Task 1: classifying the risk of Bangla prompts (safe, offensive, harmful, severe) across Bangla script, romanized and code-mixed text. Best dev-leaderboard Defense Score so far: 0.7799 (6 Dec 2026). The test phase runs 8-24 Jan 2027.
- Learning NLP basics and C++ memory management. I'll link my ML projects here when they're public.

### Not on this page

Practice repos (NeetCode solutions, small C exercises) are public but are not showcase work.
