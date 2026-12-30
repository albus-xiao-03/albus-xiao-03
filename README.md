<div align="left">
  <a href="https://albusxiao.dev/">
    <img src="assets/logo-adapt.png" width="64" alt="Albus Xiao’s personal lab">
  </a>
</div>

<div align="center">
  <img src="assets/avatar-adapt.png" width="200" alt="Albus Xiao’s illustrated avatar">
</div>

<h1 align="center">Albus Xiao</h1>

<p align="center">
  CS master’s student at Northeastern University · AI systems and developer tools
</p>

<p align="center">
  My coding agents write specs faster than I can review them.<br>
  I change the requirements faster than they can implement them.
</p>

<p align="center">
  <a href="https://albusxiao.dev/"><strong>albusxiao.dev ↗</strong></a> ·
  <a href="https://albusxiao.dev/lab/">Lab notebook</a> ·
  <a href="https://huggingface.co/albus-xiao-03">Hugging Face</a> ·
  <a href="https://albusxiao.dev/#elsewhere">Get in touch</a>
</p>

## 🛠️ ~/projects

- **[DreamData](https://github.com/albus-xiao-03/dreamdata)** — I’m building a document system that links requirements, review findings, and test plans across Markdown revisions (`.ddoc.md`). In DreamData’s own spec, a requirement kept its entry code while its acceptance criterion changed. [Does the original test plan still cover it?](https://github.com/albus-xiao-03/dreamdata#worked-example)

- **[ORBITAL](https://github.com/albus-xiao-03/orbital)** — I’m designing a Rust command-line tool to coordinate coding agents. Each Docker Sandbox would have a Python client and its own Git clone. If Claude Code hands Codex a bug, I want the next failing test case to reach the same Codex session.

- **[Lisa](https://github.com/albus-xiao-03/lisa)** — I’m building a personal secretary in Swift that makes time for ideas as well as deadlines. In the [offline Linux demo](https://github.com/albus-xiao-03/lisa#quick-start), acknowledging a reminder on a simulated iPad suppresses the pending iPhone alert and leaves the task open. [R2](https://github.com/albus-xiao-03/lisa#r2-design) explores how nearby devices could sync without a server connection.

## 🔬 ~/research

- **[Teach AI What to Ignore](https://github.com/albus-xiao-03/teach-ai-what-to-ignore)** — A street closes in Boston. One resident needs a new route. Another is staying home. Can a small model learn when a change deserves a larger model’s attention? I’ve started with a [PyTorch feature extractor](https://github.com/albus-xiao-03/teach-ai-what-to-ignore/blob/main/achgate/networks/features.py).

- **[AI Autonomy](https://github.com/albus-xiao-03/ai-autonomy)** — I built a replayable simulation of Boston’s Copley Square to study that question. One [hand-written filter](https://github.com/albus-xiao-03/ai-autonomy/blob/main/docs/inference.md#observation-filters) skips a model call when a resident’s available actions stay the same. At the [December 2026 NU Launch Labs showcase](https://albusxiao.dev/lab/building-the-data-before-learning-the-gate/#what-i-took-to-the-showcase), I presented a run with 500 simulated residents and 1,316 decision snapshots.

- **[DistriBench](https://github.com/albus-xiao-03/distribench)** — I’m building a benchmark for coding agents that develop distributed systems under time and token limits. In one of [five experimental tasks](https://huggingface.co/datasets/albus-xiao-03/DistriBench), two pickup counters accept claims for the same package while disconnected. Only one claimant should get a pickup slip, even after a lost reply and a retry.

## ⚡ ~/archive

- **[PatternMesh](https://github.com/albus-xiao-03/patternmesh) · Sundai Hack 153** — I kept missing measurements distinct from recorded zeros and used [heatmaps](https://github.com/albus-xiao-03/patternmesh/blob/main/network/docs/TRAINING_AND_HOTSPOTS.md) to inspect neural activations in irregular medical time series.

- **[AI City Sim](https://github.com/albus-xiao-03/ai-city-sim) · Sundai Hack 150** — We gave a 3D Boston an AI mayor. I worked on the Python decision engine and deterministic replay so we could revisit its decisions without calling the model again.

- **[Distilling Significance](https://github.com/albus-xiao-03/distilling-significance) · Sundai Hack 148** — On [24,000 MIND-small news impressions](https://github.com/albus-xiao-03/distilling-significance/blob/main/reports/R1_expanded_results.md#5-results), BehaviorGPT beat random ranking at predicting clicks (0.582 vs. 0.502 AUC). Popularity alone scored 0.662.

- **[Hollywood Training](https://github.com/albus-xiao-03/hollywood-training)** — I built a Qt console to watch PyTorch weights change, step through epochs, and adjust the learning rate mid-run.

## 👋 ~/about

I’d love to [compare notes](https://albusxiao.dev/#elsewhere) with anyone working on agent evaluation, selective inference, or reproducible simulations.

On [my site](https://albusxiao.dev/), press <kbd>⌘K</kbd> or <kbd>Ctrl+K</kbd>, type `tesseract`, and press Enter. Watch the little cube in my logo.