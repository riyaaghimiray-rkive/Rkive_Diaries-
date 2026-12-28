# CodeForge AI — Benchmarks that prove themselves.

**CodeForge AI** is a self-verifying multimodal benchmark generation and evaluation platform. Instead of trusting static, leaked, or tautological LLM benchmarks, CodeForge AI synthesizes domain-grounded coding tasks and procedural visual tasks—and **proves** every coding benchmark's integrity through an automated **Dual-Check Anti-Triviality Gate** before any model is evaluated.

---

## Problem Statement

Static AI benchmarks suffer from three critical failure modes:
1. **Training Data Contamination:** Public coding and vision datasets leak into model pretraining corpora, inflating scores without measuring true reasoning.
2. **Broken / Tautological Generated Tests:** LLM-generated unit tests frequently pass trivial no-op stubs (e.g., `pass` or `return True`), silently corrupting automated eval suites.
3. **Provider Lock-In:** Benchmark harnesses tightly coupled to a single SDK cannot easily compare frontier models across providers.

---

## Key Differentiators (USPs)

1. **Automated Anti-Triviality Verification Gate (`codeforge/validator.py`)**
   Every coding task is executed twice in isolated temporary sandboxes:
   - **Positive Check:** Reference solution must pass `pytest` (`returncode == 0`).
   - **Negative Check:** An empty stub (`pass`) **must fail** `pytest` (`returncode != 0`). Tasks whose tests pass on an empty stub are automatically **REJECTED** and quarantined.
2. **Zero-Leakage Synthetic Visual Benchmarks (`codeforge/visual_generator.py`)**
   Programmatically synthesizes crisp `800x600` RGB PNG reasoning tasks (`shape_counting`, `color_grid`, `bar_chart_reading`) via Pillow with exact mathematical ground truth—completely immune to web-scrape leakage.
3. **Model-Agnostic Architecture (`codeforge/llm_client.py`)**
   All generation and evaluation flows route through the `BaseLLMClient` abstract interface and `get_llm_client(...)` factory, decoupled from any single model vendor.

---

## 5-Step Pipeline Architecture

```mermaid
flowchart LR
    A["1. Repo Scanner & Visual Forge<br/>(code_generator.py / visual_generator.py)"] --> B["2. Task Package Persistence<br/>(tasks/coding/ & tasks/visual/)"]
    B --> C["3. Dual-Check Verification Gate<br/>(validator.py: Positive + Anti-Triviality)"]
    C -->|VERIFIED| D["4. Model-Agnostic Evaluator<br/>(evaluator.py -> reports/*.json)"]
    C -->|REJECTED| Q["Quarantined in<br/>validation_logs/"]
    D --> E["5. Mission Control UI & CLI<br/>(dashboard/app.py & codeforge/cli.py)"]
```

---

## Quickstart

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env and set GEMINI_API_KEY=<your_api_key>
```

### 3. Run via CLI (`codeforge/cli.py`)
```bash
# Generate and validate a coding benchmark from the local repo (or a Git URL)
python -m codeforge.cli generate-code --repo . --difficulty medium

# Generate synthetic visual reasoning tasks
python -m codeforge.cli generate-visual --type shape_counting --difficulty medium --count 2
python -m codeforge.cli generate-visual --type color_grid --difficulty hard --count 1
python -m codeforge.cli generate-visual --type bar_chart_reading --difficulty easy --count 1

# Re-run the Dual-Check Anti-Triviality Gate on all coding tasks
python -m codeforge.cli validate-all

# Evaluate a model on all verified coding + visual benchmarks
python -m codeforge.cli evaluate --model gemini-2.5-flash
```

### 4. Launch the Mission Control Dashboard
```bash
python -m streamlit run dashboard/app.py
```

---

## Swapping Providers (Gemini -> Claude) in One Line

`codeforge/llm_client.py` defines the `BaseLLMClient` interface (`generate_text`, `generate_structured`, `generate_multimodal`) and exposes `get_llm_client(provider="gemini", model_name=None)`. Adding Anthropic Claude support requires only implementing `ClaudeClient(BaseLLMClient)` and switching the factory call:

```python
client = get_llm_client(provider="claude", model_name="claude-sonnet-4-20250514")
```
