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
<a href="https://karmanya-singh30.github.io/agentguard/"><img src="assets/cards/agentguard.jpg" alt="AgentGuard demo site" width="100%"></a>
<h3>AgentGuard</h3>
A plugin for AI coding agents that checks an AI agent's tool calls against plain rules before they run. Once switched on, it can ask you first or refuse. On 800 traces written for the project, the strictest task-scoped policy cut attack success from 1.0 to 0.14, which is a best case. A content-aware layer added nothing measurable, and the README says so. 141 tests.
<br><br>
<a href="https://karmanya-singh30.github.io/agentguard/"><b>Demo</b></a> · <a href="https://github.com/Karmanya-Singh30/agentguard/blob/main/docs/AgentGuard-report.pdf">Report</a> · <a href="https://github.com/Karmanya-Singh30/agentguard">Code</a>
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
<a href="https://karmanya-singh30.github.io/StockPilot-AI/"><img src="assets/cards/stockpilot.jpg" alt="StockPilot AI app" width="100%"></a>
<h3>StockPilot AI</h3>
Rule-based inventory replenishment. It ranks stockout risk and builds a purchase plan within a budget, and a separate checker validates the plan. The Streamlit app runs entirely in your browser on sample data.
<br><br>
<a href="https://karmanya-singh30.github.io/StockPilot-AI/"><b>Live app</b></a> · <a href="https://github.com/Karmanya-Singh30/StockPilot-AI">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://karmanya-singh30.github.io/malaria-cnn/"><img src="assets/cards/malaria.jpg" alt="Malaria cell reader" width="100%"></a>
<h3>Malaria CNN</h3>
A small CNN with Grad-CAM for blood-smear cells. The trained network runs in plain JavaScript in your browser, so no images are uploaded. Educational prototype.
<br><br>
<a href="https://karmanya-singh30.github.io/malaria-cnn/"><b>Live reader</b></a> · <a href="https://github.com/Karmanya-Singh30/malaria-cnn">Code</a>
</td>
</tr>
</table>

## Team projects

- **[LEXIFY](https://github.com/Karmanya-Singh30/LEXIFY):** a Next.js app that turns legal documents into plain language. My main work was the backend AI workflows (Genkit + Gemini): summaries, clause explanations, translation, text from images, and audio.
- **[PneumoAI](https://github.com/Karmanya-Singh30/PneumoAI):** lung-sound classification with librosa features, a Random Forest and a Flask API. My main work was the backend and the model.

**Tools:** Python · scikit-learn · PyTorch · TensorFlow/Keras · pandas · Flask · Streamlit · SQL · TypeScript · pytest · GitHub Actions
