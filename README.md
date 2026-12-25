<a href="https://doi.org/10.1109/STI69347.2025.11367503">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header/header-narrow-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/header/header-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/header/header-wide-dark.svg">
    <img src="assets/header/header-wide-light.svg" width="100%" alt="Tasnimul Mohammad Fahim. I lead AI platform engineering at base360.ai, and I research how to make large neural networks small enough to be useful. A field of 108 dots, one per million parameters, with 3.5 still lit after distillation.">
  </picture>
</a>

I work on multi-tenant backends, from the API down to the data layer, and on the LLM systems that run on top of them. Outside work I rebuild core infrastructure from scratch, then test it by breaking it.

[Website](https://www.itsfahim.tech/) &nbsp; [Google Scholar](https://scholar.google.com/citations?user=WztCAdgAAAAJ) &nbsp; [LinkedIn](https://linkedin.com/in/insertfahim) &nbsp; [faahim06@gmail.com](mailto:faahim06@gmail.com)

## Research

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/figures/distillation-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/figures/distillation-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/figures/distillation-wide-dark.svg">
  <img src="assets/figures/distillation-wide-light.svg" width="100%" alt="A drawn retinal image, then a 108.1 million parameter ensemble at 95.8% validation accuracy, then a 3.5 million parameter MobileNetV2 at 90.0%. Circle areas are proportional to parameter count.">
</picture>

**[An Efficient Deep Learning Framework for Diabetic Retinopathy Classification using Generative Data Augmentation and Knowledge Distillation](https://doi.org/10.1109/STI69347.2025.11367503)**<br>
First author of seven. 2025 IEEE 7th International Conference on Sustainable Technologies for Industry 5.0 (STI), Dhaka.<br>
[IEEE Xplore](https://ieeexplore.ieee.org/document/11367503) &nbsp; [Full text on ResearchGate](https://www.researchgate.net/publication/400517249_An_Efficient_Deep_Learning_Framework_for_Diabetic_Retinopathy_Classification_using_Generative_Data_Augmentation_and_Knowledge_Distillation)

Diabetic retinopathy can cause blindness, and a model that grades it is more useful if it can run on modest hardware. We trained an EfficientNetV2-S and ViT-B/16 ensemble that reached 95.8% validation accuracy on APTOS 2019, then distilled it into a MobileNetV2 that reached 90.0% with 96.8% fewer parameters.

## Systems built from scratch

<a href="https://github.com/insertfahim/raft-kv"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/figures/raft-kv-dark.svg"><img src="assets/figures/raft-kv-light.svg" width="300" align="left" hspace="20" vspace="6" alt="Five servers: a leader copies its log to three followers while a fourth is cut off"></picture></a>

### [raft-kv](https://github.com/insertfahim/raft-kv) in Go

A replicated key-value store on my own Raft implementation, using only the standard library. Tests cut the network and crash servers at random, then check that every result is still linearizable.

<br clear="both">

<a href="https://github.com/insertfahim/quiver"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/figures/quiver-dark.svg"><img src="assets/figures/quiver-light.svg" width="300" align="left" hspace="20" vspace="6" alt="A search path descending through three layers of a graph"></picture></a>

### [quiver](https://github.com/insertfahim/quiver) in Python

A vector database with its own HNSW index, keyword search and write-ahead log. Tests compare its recall with exact search and kill the process mid-write. [Try the API](https://quiver-3i48.onrender.com/docs)

<br clear="both">

<a href="https://github.com/insertfahim/weave"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/figures/weave-dark.svg"><img src="assets/figures/weave-light.svg" width="300" align="left" hspace="20" vspace="6" alt="Two sets of threads weaving together into one"></picture></a>

### [weave](https://github.com/insertfahim/weave) in TypeScript

A collaborative text editor that merges offline edits without conflicts, on a CRDT I wrote from scratch. Property-based tests check that every copy converges. [Try the demo](https://weave-wh19.onrender.com/?room=demo)

<br clear="both">

<a href="https://github.com/insertfahim/ledgerline"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/figures/ledgerline-dark.svg"><img src="assets/figures/ledgerline-light.svg" width="300" align="left" hspace="20" vspace="6" alt="Two stacks of different blocks balancing at the same height"></picture></a>

### [ledgerline](https://github.com/insertfahim/ledgerline) in Python

A double-entry payments ledger where retries are safe and every entry balances. The rules are enforced in code and again in PostgreSQL. [Try the API](https://ledgerline-wcjx.onrender.com/docs)

<br clear="both">

<a href="https://github.com/insertfahim/sentinel-gateway"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/figures/sentinel-gateway-dark.svg"><img src="assets/figures/sentinel-gateway-light.svg" width="300" align="left" hspace="20" vspace="6" alt="Uneven traffic passing three gates and leaving evenly spaced"></picture></a>

### [sentinel-gateway](https://github.com/insertfahim/sentinel-gateway) in Go

An API gateway whose rate limits stay exact across replicas, because each check is one atomic Redis script. The README has benchmarks you can rerun.

<br clear="both">


<sub>The demos run on a free tier, so the first request can take about 50 seconds.</sub>

## Applied AI

**[IntelliMail](https://github.com/insertfahim/IntelliMail)** is an email client that searches your inbox with retrieval-augmented generation and helps draft replies.

**[Variant Analysis Evo2](https://github.com/insertfahim/variant-analysis-evo2)** scores DNA variants with the Evo 2 language model and shows them beside their ClinVar classifications.

## Experience

**base360.ai**, Tech Lead, AI Platform and Infrastructure. I joined as a founding engineer, and now own the backend architecture and lead the engineers who build it.

**Doin Tech**, Full-Stack Engineer. I built checkout, payments and identity for a consumer marketplace.

**Tools I use most:** Python, TypeScript, Go, PostgreSQL, Redis, FastAPI, React, PyTorch, Docker, AWS
