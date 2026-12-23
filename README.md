![Karmanya Singh, applied ML and software engineering](assets/karmanya-banner.png)

Third-year B.Tech AI/ML student at SIT Pune (2028). I build ML projects and developer tools, and I care most about whether a result holds up on data the model hasn't seen.

**Open to AI/ML and software engineering internships** · [LinkedIn](https://www.linkedin.com/in/karmanya-singh-4563a1191/)

## Featured: MSI Colon Fusion

<a href="https://karmanya-singh30.github.io/msi-colon-fusion/"><img src="assets/cards/msi.jpg" alt="MSI Colon Fusion results site" width="100%"></a>

Do pathology images, tumour genomics, or both predict microsatellite instability? A study on 423 TCGA colorectal cancer patients.

- **Leakage check:** the same tile classifier (StandardScaler + logistic regression, tile scores averaged per patient) scores **0.901 AUROC when tiles are split at random**, where one patient's tiles can sit in both train and test, and **0.718 when patients are kept separate**. That gap is evaluation inflation from leakage, measured in a single-seed split experiment.
- **Fusion:** adding image features to genomics gave **no detectable improvement in this study** (difference −0.003, 95% interval −0.023 to 0.016).
- Research code on public data, not a clinical tool.

**[Explore the results →](https://karmanya-singh30.github.io/msi-colon-fusion/)** · [Report](https://github.com/Karmanya-Singh30/msi-colon-fusion/blob/main/report/report.md) · [Code](https://github.com/Karmanya-Singh30/msi-colon-fusion)

## More projects you can open in your browser

<table>
<tr>
<td width="50%" valign="top">
<a href="https://satark-eas5.onrender.com"><img src="assets/cards/satark.jpg" alt="Satark flagging a fake electricity bill SMS" width="100%"></a>
<h3>Satark</h3>
Built for ForgeHacks December 2026. Satark reads a suspicious SMS or WhatsApp message, highlights the exact words that make it a scam, and says what to do next, in English and Hindi. It runs offline on a laptop. On its first run against two blind test sets it caught 28 of 45 scams and flagged 5 of 41 genuine messages, and the README reports those numbers next to the current ones.
<br><br>
<a href="https://satark-eas5.onrender.com"><b>Try it</b></a> · <a href="https://youtu.be/YMGznOjuSmg">Demo video</a> · <a href="https://github.com/Karmanya-Singh30/satark">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/NetGuard-AI/"><img src="assets/cards/netguard.jpg" alt="NetGuard AI project walkthrough" width="100%"></a>
<h3>NetGuard AI</h3>
Network intrusion detection on CIC-IDS2017 with scikit-learn. F1 is 0.997 on a random split, but recall falls to 0.10 on a held-out day whose attack types never appear in training. The walkthrough shows both numbers.
<br><br>
<a href="https://karmanya-singh30.github.io/NetGuard-AI/"><b>Walkthrough</b></a> · <a href="https://github.com/Karmanya-Singh30/NetGuard-AI">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/agentguard/"><img src="assets/cards/agentguard.jpg" alt="AgentGuard demo site" width="100%"></a>
<h3>AgentGuard</h3>
A plugin for AI coding agents that checks each tool call against plain rules before it runs. Once switched on, it can ask you first or refuse. On 800 traces written for the project, the strictest task-scoped policy cut attack success from 1.0 to 0.14, which is a best case. A content-aware layer added nothing measurable, and the README says so. 141 tests.
<br><br>
<a href="https://karmanya-singh30.github.io/agentguard/"><b>Demo</b></a> · <a href="https://github.com/Karmanya-Singh30/agentguard/blob/main/docs/AgentGuard-report.pdf">Report</a> · <a href="https://github.com/Karmanya-Singh30/agentguard">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/queryverse/"><img src="assets/cards/queryverse.jpg" alt="QUERYVERSE flagging a full table scan and suggesting an index" width="100%"></a>
<h3>QUERYVERSE</h3>
Shows why a SQL query is slow, then tries suggested indexes and rewrites on a disposable copy, checks whether the result is the same on your data, and benchmarks both. It never writes to the original database. In the Arena example on its sample database, one index made the query 2.14x faster and none of the suggested rewrites helped. SQLite, optional DuckDB, FastAPI and React.
<br><br>
<a href="https://karmanya-singh30.github.io/queryverse/"><b>Recorded demo</b></a> · <a href="https://github.com/Karmanya-Singh30/queryverse/blob/main/docs/LIMITS.md">Limits</a> · <a href="https://github.com/Karmanya-Singh30/queryverse">Code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/agentmesh/"><img src="assets/cards/agentmesh.jpg" alt="AgentMesh dashboard picking an agent for a task" width="100%"></a>
<h3>AgentMesh</h3>
A local registry where AI agents and MCP tools are found by the meaning of their descriptions and called by a router. A benchmark with simulated agents, over 10 seeds and 7 scenarios, asked whether ranking agents by their track record helps. It scored lower than plain semantic ranking in all 7 (one gap is too small to call), so the live router does not use it.
<br><br>
<a href="https://karmanya-singh30.github.io/agentmesh/"><b>Recorded demo</b></a> · <a href="https://github.com/Karmanya-Singh30/agentmesh/blob/main/docs/report.md">Report</a> · <a href="https://github.com/Karmanya-Singh30/agentmesh">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/crashlab/"><img src="assets/cards/crashlab.jpg" alt="CrashLab overview of a scan with findings by severity" width="100%"></a>
<h3>CrashLab</h3>
Takes a ZIP or a public GitHub URL and runs Semgrep, Bandit, Gitleaks and OSV-Scanner without executing the project's code, then merges duplicate findings and ranks them, with the evidence for each. Across 12 test repos it cut 4,453 raw findings to 4,009. It labels every static result as predicted, not measured.
<br><br>
<a href="https://karmanya-singh30.github.io/crashlab/"><b>Demo scan</b></a> · <a href="https://github.com/Karmanya-Singh30/crashlab">Code</a>
</td>
</tr>
</table>

Two smaller ones that also run in the browser:

- **[StockPilot AI](https://karmanya-singh30.github.io/StockPilot-AI/):** rule-based inventory replenishment. It ranks stockout risk, builds a purchase plan within a budget, and a separate checker validates the plan. [Code](https://github.com/Karmanya-Singh30/StockPilot-AI)
- **[Malaria CNN](https://karmanya-singh30.github.io/malaria-cnn/):** a small CNN with Grad-CAM for blood-smear cells, running in plain JavaScript so no images are uploaded. It is an educational prototype. [Code](https://github.com/Karmanya-Singh30/malaria-cnn)

## Team projects

- **[LEXIFY](https://github.com/Karmanya-Singh30/LEXIFY):** a Next.js app that turns legal documents into plain language. My main work was the backend AI workflows (Genkit + Gemini): summaries, clause explanations, translation, text from images, and audio.
- **[PneumoAI](https://github.com/Karmanya-Singh30/PneumoAI):** lung-sound classification with librosa features, a Random Forest and a Flask API. My main work was the backend and the model.

**Tools:** Python, scikit-learn, PyTorch, TensorFlow/Keras, pandas, FastAPI, Flask, Streamlit, SQL, TypeScript, React, pytest and GitHub Actions.
