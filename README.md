![Karmanya Singh, applied ML and software engineering](assets/karmanya-banner.png)

# Karmanya Singh

Third-year B.Tech AI/ML student at Symbiosis Institute of Technology, Pune (graduating 2028). I build Python ML projects and developer tools, and I care most about whether a result holds up on data it hasn't seen.

**Open to AI/ML and software engineering internships** · [LinkedIn](https://www.linkedin.com/in/karmanya-singh-4563a1191/)

**Live sites:** [MSI Colon Fusion results](https://karmanya-singh30.github.io/msi-colon-fusion/) · [AgentGuard demo](https://karmanya-singh30.github.io/agentguard/) · [NetGuard walkthrough](https://karmanya-singh30.github.io/NetGuard-AI/) · [StockPilot app](https://karmanya-singh30.github.io/StockPilot-AI/) · [Malaria cell reader](https://karmanya-singh30.github.io/malaria-cnn/)

## Start here: MSI Colon Fusion

A research study on 423 TCGA colorectal cancer patients: do pathology images, tumour genomics, or both predict microsatellite instability?

- **Leakage check:** the same tile classifier (StandardScaler + logistic regression, tile scores averaged per patient) scores **0.901 AUROC when tiles are split at random**, where one patient's tiles can sit in both train and test, and **0.718 when patients are kept separate**. That gap is evaluation inflation from leakage, measured in a single-seed split experiment.
- **Fusion:** adding image features to genomics gave **no detectable improvement in this study** (difference −0.003, 95% interval −0.023 to 0.016).
- Research code on public data, not a clinical tool.

[Explore the results](https://karmanya-singh30.github.io/msi-colon-fusion/) · [Read the report](https://github.com/Karmanya-Singh30/msi-colon-fusion/blob/main/report/report.md) · [View the code](https://github.com/Karmanya-Singh30/msi-colon-fusion)

## Also building: AgentGuard

A guard for AI coding agents' tool calls, shipped as a Claude Code plugin. It checks each call against plain rules before it runs, with no LLM in the decision. Once switched on (it starts in watch mode), it can ask you first or refuse. Every decision goes into a hash-chained log with signed checkpoints.

- On 800 attack and benign traces written for the project, the tightest task-scoped policy cut attack success from 1.0 to 0.14 with no benign false positives. That is a best case, because the policy is told each task's allowed actions.
- A content-aware risk layer added nothing measurable on top, and the README reports it as a null result.
- 141 tests, with CI on Ubuntu and Windows. It's a research prototype, not a security boundary.

[Try the in-browser demo](https://karmanya-singh30.github.io/agentguard/) · [Read the report (PDF)](https://github.com/Karmanya-Singh30/agentguard/blob/main/docs/AgentGuard-report.pdf) · [View the code](https://github.com/Karmanya-Singh30/agentguard)

## Selected projects

| Project | What it shows |
| --- | --- |
| [NetGuard AI](https://github.com/Karmanya-Singh30/NetGuard-AI) · [walkthrough](https://karmanya-singh30.github.io/NetGuard-AI/) | Intrusion detection on CIC-IDS2017 with scikit-learn. F1 is 0.997 on a random split, but recall falls to 0.10 on a held-out day whose attack types (DDoS, PortScan, Bot) never appear in training. The walkthrough shows both. |
| [StockPilot AI](https://github.com/Karmanya-Singh30/StockPilot-AI) · [live app](https://karmanya-singh30.github.io/StockPilot-AI/) | Rule-based inventory replenishment. It ranks stockout risk, builds a purchase plan within a budget, and a separate checker validates the plan. The Streamlit app runs in your browser on sample data. |
| [Malaria CNN](https://github.com/Karmanya-Singh30/malaria-cnn) · [live reader](https://karmanya-singh30.github.io/malaria-cnn/) | Small CNN with Grad-CAM for blood-smear cells. The trained network runs in plain JavaScript in your browser, so no images are uploaded. Educational prototype. |
| [LEXIFY](https://github.com/Karmanya-Singh30/LEXIFY) | Team project: a Next.js app that turns legal documents into plain language. My main work was the backend AI workflows (Genkit + Gemini): summarising, explaining clauses, translating, reading text from images, and audio. |
| [PneumoAI](https://github.com/Karmanya-Singh30/PneumoAI) | Team project: lung-sound classification with librosa features, a Random Forest and a Flask API. My main work was the backend and the model. |

**Tools I use:** Python, scikit-learn, PyTorch, TensorFlow/Keras, pandas, Flask, Streamlit, SQL, TypeScript, pytest, GitHub Actions.
