<div align="center">
  <img src="./assets/profile-header.svg" alt="Nishant Bothra — a developer space for ML systems, security and research" width="100%">
</div>

<div align="center">
  <a href="https://github.com/nishantwhat">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://in.linkedin.com/in/nishant-bothra">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:bothranishant1@gmail.com">Email</a>
</div>

<br>

<table>
<tr>
<td width="58%" valign="top">

### `$ whoami`

I build and study software at the intersection of **machine learning, security, and systems**. This is a field notebook for projects that make those ideas tangible: local-first tools, practical detection pipelines, and research into more efficient AI.

</td>
<td width="42%" valign="top">

```text
┌─ nishant@workbench ──────────────────┐
│  focus    / ML systems · security    │
│  mode     / build → measure → refine │
│  signal   / curious, not finished    │
└──────────────────────────────────────┘
```

</td>
</tr>
</table>

<p align="center">
  <sub><code>STATUS: EXPLORING</code> &nbsp; <code>INTERESTS: RELIABLE AI · DEFENSIVE SYSTEMS · EFFICIENT COMPUTING</code></sub>
</p>

---

## Selected work

Eight small windows into the workbench. Each diagram is a visual shorthand for the system—not a product screenshot.

<table>
<tr>
<td width="50%" valign="top">
  <img src="./assets/project-codesentinel.svg" alt="CodeSentinel: source tree flowing through static analysis, specialist agents and local synthesis" width="100%">
  <h3><a href="https://github.com/nishantwhat/CodeSentinel">01 / CodeSentinel</a></h3>
  <p><em>Local-first code review and incremental documentation.</em></p>
  <p>Deterministic AST analysis feeds ten specialized worker agents and a 14B synthesis model. Hybrid retrieval combines HNSW symbol search with import-aware dependency graph expansion.</p>
  <sub><b>ENGINEERING NOTES</b> · AST static rules · 10-agent review · HNSW + NetworkX · Ollama</sub><br>
  <sub><b>BUILT WITH</b> · Python · ChromaDB · SQLite · NetworkX · Ollama</sub>
</td>
<td width="50%" valign="top">
  <img src="./assets/project-api-abuse.svg" alt="API Abuse Detection: request signals and rolling behavior feed a threat classifier" width="100%">
  <h3><a href="https://github.com/nishantwhat/api-abuse-detection">02 / API Abuse Detection</a></h3>
  <p><em>Layer-7 threat classification from nested HTTP traffic logs.</em></p>
  <p>Transforms lexical, request-level and stateful behavioral features into multi-class abuse predictions across SQLi, XSS, RCE, traversal and other attack categories.</p>
  <sub><b>ENGINEERING NOTES</b> · 60-second rolling features · macro-F1 evaluation · model artifacts</sub><br>
  <sub><b>BUILT WITH</b> · Python · Pandas · NumPy · Scikit-learn</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="./assets/project-securefs.svg" alt="SecureFS: key derivation, authenticated encryption and secure deletion" width="100%">
  <h3><a href="https://github.com/nishantwhat/SecureFS">03 / SecureFS</a></h3>
  <p><em>A terminal-native cryptographic file security engine.</em></p>
  <p>AES-256-GCM encryption, PBKDF2 key derivation, authentication tags and interface-driven secure deletion profiles are composed through a Java service layer.</p>
  <sub><b>ENGINEERING NOTES</b> · tamper-evident output · 310K+ KDF rounds · secure wipe modes</sub><br>
  <sub><b>BUILT WITH</b> · Java · Gradle · AES-GCM · PBKDF2 · SHA-256</sub>
</td>
<td width="50%" valign="top">
  <img src="./assets/project-hiresense.svg" alt="HireSense: streamed candidate profiles are filtered and ranked" width="100%">
  <h3><a href="https://github.com/nishantwhat/HireSense">04 / HireSense</a></h3>
  <p><em>Adversarial, CPU-only candidate discovery and ranking.</em></p>
  <p>Streams 100,000 profiles, filters impossible timelines and low-engagement profiles, then ranks the top semantic candidates under strict memory and runtime constraints.</p>
  <sub><b>ENGINEERING NOTES</b> · &lt;16 GB RAM · streaming ingestion · 60/40 final blend</sub><br>
  <sub><b>BUILT WITH</b> · Python · Pandas · TF-IDF · Scikit-learn</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="./assets/project-utxo.svg" alt="UTXO: wallet, IP and transaction entities form an explainable alert graph" width="100%">
  <h3><a href="https://github.com/nishantwhat/UTXO">05 / UTXO</a></h3>
  <p><em>Fused blockchain and P2P analysis for Bitcoin anomaly detection.</em></p>
  <p>Builds a wallet/IP/TXID entity graph from synthetic transaction traffic, adds graph and behavioral features, and reports explainable ranked alerts.</p>
  <sub><b>ENGINEERING NOTES</b> · entity graph · Extended Isolation Forest · TreeSHAP · synthetic ground truth</sub><br>
  <sub><b>BUILT WITH</b> · Python · Pandas · NetworkX · Streamlit · PyVis · Docker</sub>
</td>
<td width="50%" valign="top">
  <img src="./assets/project-greenai.svg" alt="GreenAI: model optimization moves through an energy and accuracy trade-off" width="100%">
  <h3><a href="https://github.com/nishantwhat/green_ai">06 / GreenAI</a> &nbsp; <sub>RESEARCH SPOTLIGHT</sub></h3>
  <p><em>Hardware-aware model optimization and energy-efficiency research.</em></p>
  <p>Benchmarks quantization, structural pruning and knowledge distillation for an edge deployment sentiment model using CodeCarbon telemetry.</p>
  <sub><b>RESEARCH SIGNAL</b> · CPU/GPU energy · 45% CPU result · 71% GPU result · Pareto analysis</sub><br>
  <sub><b>BUILT WITH</b> · Python · PyTorch · Hugging Face · CodeCarbon · Scikit-learn</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="./assets/project-context-archaeologist.svg" alt="Context Archaeologist: lead, scout and auditor agents reconcile cited archive evidence" width="100%">
  <h3><a href="https://github.com/nishantwhat/ContextArchaeologist">07 / Context Archaeologist</a></h3>
  <p><em>Multi-agent investigation of fragmented workplace archives.</em></p>
  <p>A LangGraph lead/scout/auditor workflow reconstructs timelines, resolves authority and contradictions, and abstains when citation evidence is missing.</p>
  <sub><b>ENGINEERING NOTES</b> · 3-agent workflow · 13-document corpus · 76 passages · 14 tests</sub><br>
  <sub><b>BUILT WITH</b> · Python · LangGraph · Ollama · RapidFuzz · Streamlit</sub>
</td>
<td width="50%" valign="top">
  <img src="./assets/project-robustrag.svg" alt="RobustRAG: retrieval context and answer signals flow through hallucination classifiers" width="100%">
  <h3><a href="https://github.com/nishantwhat/RobustRAG">08 / RobustRAG</a></h3>
  <p><em>Hallucination detection for retrieval-augmented generation.</em></p>
  <p>Compares answer-preserving and intelligent-context tokenization strategies against RAGTruth with classical, DeBERTa and Longformer classifiers.</p>
  <sub><b>RESEARCH SIGNAL</b> · 17,790 records · 79.78% best accuracy · 2,700 test records</sub><br>
  <sub><b>BUILT WITH</b> · Python · PyTorch · Transformers · Longformer · DeBERTa</sub>
</td>
</tr>
</table>

---

## Research / in the wild

<table>
<tr>
<td width="22%" align="center" valign="middle">
  <sub>CONFERENCE PAPER</sub><br>
  <strong>ICSIT 2026</strong><br>
  IEEE · <code>70359</code>
</td>
<td width="78%" valign="middle">
  <h3><a href="https://github.com/nishantwhat/green_ai">Hardware-Aware Green AI: Energy-Efficient Optimization of NLP Models Using Quantization, Pruning, and Distillation</a></h3>
  <p><b>Co-author</b> · 2nd International Conference on Sustainability, Innovation &amp; Technology · September 26–27, 2026</p>
  <p>Quantization, pruning and knowledge distillation evaluated through model performance and computational energy trade-offs.</p>
</td>
</tr>
</table>

---

## The toolkit

Technologies represented across the featured projects and public repositories.

<table>
<tr>
<td width="50%" valign="top">
  <h4>01 / Languages</h4>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,java,cpp,javascript,r&theme=dark">
    <img src="https://skillicons.dev/icons?i=python,java,cpp,javascript,r&theme=light" alt="Python, Java, C++, JavaScript and R" width="300">
  </picture>
  <h4>02 / Machine learning</h4>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=pytorch,sklearn,huggingface&theme=dark">
    <img src="https://skillicons.dev/icons?i=pytorch,sklearn,huggingface&theme=light" alt="PyTorch, scikit-learn and Hugging Face" width="180">
  </picture>
</td>
<td width="50%" valign="top">
  <h4>03 / Data &amp; graphs</h4>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=pandas,numpy&theme=dark">
    <img src="https://skillicons.dev/icons?i=pandas,numpy&theme=light" alt="Pandas and NumPy" width="120">
  </picture><br>
  <sub>NetworkX · ChromaDB · PyVis · RapidFuzz</sub>
  <h4>04 / Systems &amp; tooling</h4>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=gradle,docker,linux,git,sqlite&theme=dark">
    <img src="https://skillicons.dev/icons?i=gradle,docker,linux,git,sqlite&theme=light" alt="Gradle, Docker, Linux, Git and SQLite" width="300">
  </picture><br>
  <sub>LangGraph · Ollama · Streamlit · CodeCarbon</sub>
</td>
</tr>
</table>

<details>
<summary><code>~/notepad/currently-exploring</code> &nbsp; <sub>open the notebook</sub></summary>
<br>
<code>reliable agent workflows</code> &nbsp; <code>efficient inference</code> &nbsp; <code>defensive systems</code>
<br><br>
<sub>Editable note: swap these themes for whatever is on your mind lately.</sub>
</details>

---

## Activity / telemetry

<table>
<tr>
<td width="50%" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=nishantwhat&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github">
    <img src="https://github-readme-stats.vercel.app/api?username=nishantwhat&show_icons=true&theme=default&hide_border=true&include_all_commits=true&count_private=true" width="100%" alt="GitHub statistics">
  </picture>
</td>
<td width="50%" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=nishantwhat&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&size_weight=0.5&count_weight=0.5">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nishantwhat&layout=compact&theme=default&hide_border=true&langs_count=8" width="100%" alt="Top programming languages">
  </picture>
</td>
</tr>
</table>

<div align="center">
  <sub>STREAK / DAILY RHYTHM</sub><br>
  <img src="https://streak-stats.demolab.com?user=nishantwhat&theme=tokyonight&hide_border=true&date_format=j%20M%5B%20Y%5D" alt="GitHub contribution streak" width="70%">
</div>

<div align="center">
  <sub>CONTRIBUTION SIGNAL / OVER TIME</sub><br>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nishantwhat&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" width="100%">
</div>

<div align="center">
  <sub>MILESTONES</sub><br>
  <img src="https://github-profile-trophy.vercel.app/?username=nishantwhat&theme=tokyonight&no-frame=true&no-bg=true&margin-w=8&row=1" alt="GitHub profile trophies" width="100%">
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nishantwhat/nishantwhat/output/github-contribution-grid-snake-dark.svg">
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/nishantwhat/nishantwhat/output/github-contribution-grid-snake.svg" width="100%">
  </picture>
</div>

<br>

<div align="center">
  <sub>Thanks for stopping by.</sub><br>
  <code>keep building / keep asking better questions</code><br><br>
  <a href="mailto:bothranishant1@gmail.com">Say hello</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/nishantwhat?tab=repositories">Explore the repositories</a>
</div>
