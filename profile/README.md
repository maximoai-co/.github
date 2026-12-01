<p align="center">
  <a href="https://maximoai.co">
    <img alt="Maximo AI: Africa's frontier AI lab" src="./assets/banner.webp" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://maximoai.co"><strong>maximoai.co</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://maximoai.co/platform">Maximo Platform</a>
  &nbsp;&middot;&nbsp;
  <a href="https://kydanet.com">Kydanet</a>
  &nbsp;&middot;&nbsp;
  <a href="https://mytabulon.com">MyTabulon</a>
  &nbsp;&middot;&nbsp;
  <a href="https://maximoai.co/syntax">Maximo Syntax</a>
  &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/spaces/maximoai-co/delphi-leaderboard">DELPHI-0</a>
  &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/maximoai-co">Hugging Face</a>
</p>

---

# Maximo AI

**Africa's frontier AI lab.** Built in Lagos, Nigeria, for Africa and the world.

Maximo AI works across the whole stack: our own frontier model families, consumer and builder products, open-source developer tools, and open research.

## Models

| Family | Focus |
| :--- | :--- |
| **Maximo Atlas** | Flagship family for chat, coding, and agents: `Atlas 1.5`, `Atlas 1.5 Ultra Fast`, and `Atlas 1.6 Preview` |
| **Maximo Pandora** | Frontier reasoning and multimodal family, from `Pandora 3.9 Pro` to `Pandora 3.9 Nano` (`Pandora 4 Pro` coming) |
| **Maximo Cyber** | Dedicated security models: `Cyber Blue` for defense and `Cyber Red` for authorized offensive work |
| **Maximo Decisions** | Fast decisions inside agent loops: where a task should route, and how hard to think |

Every Maximo model is available through one OpenAI-compatible [Maximo API](https://maximoai.co/platform), in [Maximo Chat](https://maximoai.co), and across our products.

## Products

<p align="center">
  <a href="https://kydanet.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/ecosystem-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="./assets/ecosystem-light.png">
      <img alt="Maximo AI product ecosystem: Kydanet, MyTabulon, Maximo Syntax, Maximo Platform, and Kydanet Beings" src="./assets/ecosystem-dark.png" width="100%">
    </picture>
  </a>
</p>

| Brand | What it does |
| :--- | :--- |
| <a href="https://kydanet.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/kydanet-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/kydanet-light.svg"><img alt="Kydanet" src="./assets/kydanet-dark.svg" height="22"></picture></a> | Social app and agent operating environment where people and their AI Agents chat, post, email, and build together on Linux VMs, powered by live Kydanet Beings. **[kydanet.com](https://kydanet.com)** |
| <a href="https://mytabulon.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/mytabulon-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/mytabulon-light.svg"><img alt="MyTabulon" src="./assets/mytabulon-dark.svg" height="22"></picture></a> | Business operating system (CRM, invoices, payments, accounting, tasks) and the MyTabulon Coding Plan for developers. **[mytabulon.com](https://mytabulon.com)** |
| <a href="https://maximoai.co/syntax"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/syntax-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/syntax-light.svg"><img alt="Maximo Syntax" src="./assets/syntax-dark.svg" height="20"></picture></a> | Coding agent for the terminal and native desktop. Open source: [`maximo-syntax-cli`](https://github.com/maximoai-co/maximo-syntax-cli) &middot; [`maximo-syntax-desktop`](https://github.com/maximoai-co/maximo-syntax-desktop) &middot; [`maximo-syntax-security`](https://github.com/maximoai-co/maximo-syntax-security). **[maximoai.co/syntax](https://maximoai.co/syntax)** |
| <a href="https://maximoai.co/platform"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/maximo-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/maximo-light.svg"><img alt="Maximo AI" src="./assets/maximo-dark.svg" height="22"></picture></a> | Unified OpenAI-compatible API, developer console, and Quick Chat for every Maximo model family. **[maximoai.co/platform](https://maximoai.co/platform)** |

## Open Research

<p align="center">
  <a href="https://huggingface.co/spaces/maximoai-co/delphi-leaderboard">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/research-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/research-light.svg">
      <img alt="Maximo AI Research: DELPHI-0 African language tokenization benchmark" src="./assets/research-dark.svg" width="100%">
    </picture>
  </a>
</p>

Our first open research release is **PROMETHEUS v2: what African languages pay for tokenization** (Daniel Jonah Johnson, 3 December 2026), with open benchmarks, models, and follow-up studies ahead.

- **The tokenization tax:** Under GPT-4o (`o200k_base`), the median African language in FLORES-200 costs **`1.82×`** the tokens of English for the same 1,012 parallel sentences (Unicode NFC). Tifinagh-script languages reach **`10.21×`**.
- **Tone marks and silent deletion:** Writing Yorùbá with tone marks adds **`1.22×` to `1.45×`** tokens across 16 of 17 audited tokenizers (BLOOM `1.04×`). On decomposed Unicode (NFD), XLM-R (`82.6%` kept) and NLLB-200 (`83.0%` kept) silently drop about **17%** of Yorùbá tone marks.
- **Learned chunking (MOIRAI):** Our open reimplementation of H-Net dynamic chunking enforces one rule: no chunk starts inside a character. Every tested language lands between **`0.87×` and `1.18×`** English positions (Amharic included), compared to **`6.14×`** under BPE.

| Release artifact | Link |
| :--- | :--- |
| **DELPHI-0 Live Leaderboard** | [huggingface.co/spaces/maximoai-co/delphi-leaderboard](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard) &middot; [Submit a tokenizer](https://github.com/maximoai-co/prometheus/issues/new?template=submit-tokenizer.yml) |
| **Paper (PDF)** | [prometheus_v2.pdf](https://github.com/maximoai-co/prometheus/blob/main/paper/prometheus_v2.pdf) |
| **DELPHI-0 Dataset** | [huggingface.co/datasets/maximoai-co/delphi-0](https://huggingface.co/datasets/maximoai-co/delphi-0) (17 tokenizers &times; 57 languages, CC BY 4.0) |
| **Training Records & Checkpoints** | [Run records (42 runs)](https://huggingface.co/datasets/maximoai-co/prometheus) &middot; [Model checkpoints (42 models)](https://huggingface.co/maximoai-co/prometheus-v2-models) |
| **Code, Verification & Errata** | [`maximoai-co/prometheus`](https://github.com/maximoai-co/prometheus) &middot; [CHECKS.md (113/113)](https://github.com/maximoai-co/prometheus/blob/main/CHECKS.md) &middot; [ERRATA.md](https://github.com/maximoai-co/prometheus/blob/main/ERRATA.md) |

## Work with us

- **Website:** [maximoai.co](https://maximoai.co) &middot; **News:** [maximoai.co/news](https://maximoai.co/news) &middot; **Brand Kits:** [maximoai.co/brand](https://maximoai.co/brand)
- **Community:** [Hugging Face](https://huggingface.co/maximoai-co) &middot; [X (@AskMaximoAI)](https://x.com/AskMaximoAI) &middot; [LinkedIn](https://linkedin.com/company/maximo-ai-co)
- **Researchers, engineers, partners and investors:** **dev@maximoai.co**

---

<sub>Maximo AI Ltd &middot; RC 8496452 &middot; Lagos, Nigeria</sub>
