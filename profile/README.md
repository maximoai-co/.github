<p align="center">
  <a href="https://huggingface.co/spaces/maximoai-co/delphi-leaderboard">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
      <img alt="Maximo AI Research: DELPHI-0 African language tokenization benchmark" src="./assets/hero-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://huggingface.co/spaces/maximoai-co/delphi-leaderboard"><strong>DELPHI-0 Live Leaderboard</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/maximoai-co/prometheus/blob/main/paper/prometheus_v2.pdf">PROMETHEUS v2 Paper (PDF)</a>
  &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/datasets/maximoai-co/delphi-0">DELPHI-0 Dataset</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/maximoai-co/prometheus/blob/main/CHECKS.md">CHECKS.md (113/113)</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/maximoai-co/prometheus/issues/new?template=submit-tokenizer.yml"><strong>Submit a Tokenizer</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://maximoai.co">maximoai.co</a>
</p>

---

**Maximo AI Research** (Maximo AI Ltd, Lagos) builds open benchmarks, datasets, and tooling for African-language AI. Our flagship living benchmark, **[DELPHI-0](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard)** (part of **[PROMETHEUS v2](https://github.com/maximoai-co/prometheus)**), measures what modern LLM and multilingual tokenizers charge all 56 African languages in FLORES-200 relative to English on the same 1,012 parallel devtest sentences (Unicode NFC), alongside Yorùbá tone-mark taxes, NFD Unicode penalties, and silent tone-mark deletion.

### DELPHI-0 headline findings

| Metric | Measured result | Scope | Explore |
| :--- | :--- | :--- | :--- |
| Median African language premium | **`1.82×`** English | GPT-4o (`o200k_base`), 56 languages, NFC | [Leaderboard](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard?view=leaderboard) |
| Worst-case script premium | **`10.21×`** English | Tamasheq (Tifinagh) under `o200k_base`, NFC | [Languages](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard?view=languages&lang=taq_Tfng&tok=o200k) |
| Yorùbá tone-mark tax | **`1.22×` to `1.45×`** | 16 of 17 tokenizers, NFC vs tone-stripped (BLOOM `1.04×`) | [Tone & Unicode](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard?view=tone) |
| Silent tone-mark deletion (NFD) | **`17.4%`** / **`17.0%`** lost | XLM-R (`82.6%` kept) and NLLB-200 (`83.0%` kept) | [Tone & Unicode](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard?view=tone) |

Every figure is recomputed from saved artifacts in [CHECKS.md](https://github.com/maximoai-co/prometheus/blob/main/CHECKS.md) (113/113 claims verified), and public corrections to v1 are documented in [ERRATA.md](https://github.com/maximoai-co/prometheus/blob/main/ERRATA.md).

### Submit a tokenizer

When a lab ships a new model, open a **[tokenizer submission issue](https://github.com/maximoai-co/prometheus/issues/new?template=submit-tokenizer.yml)** with any public Hugging Face repo containing `tokenizer.json` (or a `tiktoken` encoding name), or run the pinned CPU audit locally in under a minute and open a PR on [`maximoai-co/prometheus`](https://github.com/maximoai-co/prometheus):

```bash
python scripts/add_tokenizer.py \
  --name "Model Name" --family "Lab" \
  --hf "org/model-repo" --category recent_llm \
  --data ./data
```

### Public repositories and artifacts

| Resource | Description | Link |
| :--- | :--- | :--- |
| **`prometheus`** | PROMETHEUS v2 paper, DELPHI-0 benchmark code, checked results (`CHECKS.md`), `ERRATA.md`, and tokenizer submission scripts | [github.com/maximoai-co/prometheus](https://github.com/maximoai-co/prometheus) |
| **DELPHI-0 Live Space** | Interactive living leaderboard across 17 tokenizers and 56 African languages | [huggingface.co/spaces/maximoai-co/delphi-leaderboard](https://huggingface.co/spaces/maximoai-co/delphi-leaderboard) |
| **DELPHI-0 Dataset** | Full per-language counts, orthography audits, and round-trip CSV/JSON artifacts (CC BY 4.0) | [huggingface.co/datasets/maximoai-co/delphi-0](https://huggingface.co/datasets/maximoai-co/delphi-0) |
| **PROMETHEUS Checkpoints** | 42 reproducible byte, BPE, and MOIRAI learned-chunking checkpoints | [huggingface.co/maximoai-co/prometheus-v2](https://huggingface.co/maximoai-co/prometheus-v2) |
| **Maximo Syntax** | Agentic engineering CLI, desktop workspace, and security scanner | [`maximo-syntax`](https://github.com/maximoai-co/maximo-syntax) &middot; [`maximo-syntax-cli`](https://github.com/maximoai-co/maximo-syntax-cli) &middot; [`maximo-syntax-desktop`](https://github.com/maximoai-co/maximo-syntax-desktop) &middot; [`maximo-syntax-security`](https://github.com/maximoai-co/maximo-syntax-security) |

---

<sub>Maximo AI Ltd, Lagos, Nigeria &middot; Research lead: Daniel Jonah Johnson (<a href="https://orcid.org/0009-0001-3020-1941">ORCID 0009-0001-3020-1941</a>) &middot; <a href="https://maximoai.co">maximoai.co</a> &middot; <a href="https://x.com/AskMaximoAI">@AskMaximoAI</a></sub>
