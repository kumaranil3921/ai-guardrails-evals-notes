# LLM03:2025 — Supply Chain

> **Source:** [OWASP GenAI Security Project — LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)
> **Track:** AI Guardrails & Evals Engineer (8-Week Roadmap)

## 1. What is an LLM Supply Chain Vulnerability? (In Simple Words)

In traditional software, supply-chain risk means a buggy or hacked library (`pip`/`npm`).

In AI apps, you also rely on **external models, LoRA adapters, public datasets, merge/conversion tools, cloud GPUs, and API vendor policies**. If *any* piece you pull in is tampered with, outdated, or legally restricted, your entire app can produce biased outputs, leak data, or get hacked.

> **Why models are harder to trust than code:** A model file is a **binary black box**. Unlike open-source code, you can't just skim the weights to spot a backdoor—a compromised model can score great on standard benchmarks while behaving maliciously on specific triggers.

## 2. Where Supply Chain Attacks Happen (Visual Diagram)

```mermaid
flowchart LR
    subgraph Inputs["External Supply Chain"]
        P["PyPI / npm Packages"]
        D["Public Datasets"]
        M["Pre-Trained Models & LoRA Adapters"]
        C["Merge / Format Conversion Services"]
        V["API Vendor T&Cs & Cloud / GPUs"]
    end

    P --> APP["Your LLM Application"]
    D --> APP
    M --> APP
    C --> APP
    V --> APP

    APP --> R1["Backdoors & Fake Outputs"]
    APP --> R2["Malware / Server Breach"]
    APP --> R3["Data Leaks & Licensing Violations"]
```

## 3. All 9 OWASP Common Risk Types (Simplified)

| # | Risk Type | What It Means in Plain English |
| :--- | :--- | :--- |
| **1** | **Third-party package vulnerabilities** | Outdated or malicious Python/JS packages (same as **OWASP A06:2021**), especially risky inside ML/fine-tuning pipelines. |
| **2** | **Licensing risks** | Mixing models or datasets with restrictive open-source/commercial licenses can trigger legal trouble. |
| **3** | **Outdated or deprecated models** | Relying on old models that no longer get security fixes or updates. |
| **4** | **Vulnerable pre-trained models** | Models downloaded from hubs can hide biases, backdoors, or direct weight edits (e.g., **ROME / "lobotomisation"**). |
| **5** | **Weak model provenance** | Model Cards don't cryptographically prove who actually trained the model; attackers can spoof accounts or upload lookalike repos. |
| **6** | **Vulnerable LoRA adapters** | Lightweight fine-tuning adapters bolted onto a base model (via `vLLM` / `OpenLLM` or merges) can inject hidden malicious behavior. |
| **7** | **Collaborative merge / conversion exploits** | Shared model-merging pipelines and automated format-conversion bots can be abused to bypass reviews and inject code. |
| **8** | **On-device LLM supply chain risks** | Compromised firmware/OS or reverse-engineered mobile apps repackaged with tampered local models. |
| **9** | **Unclear T&Cs & privacy policies** | Vague vendor terms allow your users' data to be used for training or expose copyright issues. |

## 4. All 13 OWASP Sample Attack Scenarios (Simplified)

| # | Scenario | What Actually Happened / How It Works |
| :--- | :--- | :--- |
| **1** | **Vulnerable Python library** | Malicious PyPI PyTorch dependency steals dev credentials; **Shadow Ray** exploited the Ray AI framework across many servers. |
| **2** | **Direct model tampering** | **PoisonGPT**: researchers surgically edited GPT-J-6B weights and put it on Hugging Face to spread targeted fake news undetected by normal checks. |
| **3** | **Fine-tuning a popular model** | Attacker removes safety guardrails via fine-tuning, keeps high benchmark scores, and hides a targeted trigger (e.g., biased insurance answers). |
| **4** | **Unverified pre-trained models** | App deploys a popular hub model without checking provenance, pulling in hidden malicious behavior or bias. |
| **5** | **Compromised LoRA supplier** | A third-party LoRA adapter gets poisoned and merged into an LLM on Hugging Face. |
| **6** | **Supplier infiltration** | Attacker infiltrates a supplier building a LoRA adapter for an on-device/vLLM model, adding a covert trigger. |
| **7** | **CloudBorne & CloudJacking** | Exploiting shared cloud firmware/virtualization layers to compromise the physical servers or instances running LLMs. |
| **8** | **LeftoverLocals (`CVE-2023-4969`)** | Leaked GPU local memory lets an attacker read another user's LLM outputs on shared GPUs/workstations. |
| **9** | **Fake *WizardLM* uploads** | After the original *WizardLM* was removed, attackers uploaded fake lookalike models with the same name containing backdoors/malware. |
| **10** | **Merge / conversion bot exploit** | Attacking a model-merge or Safetensors conversion service to inject malicious code into public models (reported by HiddenLayer). |
| **11** | **Reverse-engineered mobile apps** | Tampering with models inside mobile apps (real predictive-AI attack hit 116 Google Play apps) and redistributing them via social engineering. |
| **12** | **Dataset poisoning** | Poisoning public training datasets to plant a subtle backdoor favoring specific companies. |
| **13** | **Silent T&Cs / privacy shift** | Model provider changes terms to train on your app's data unless you explicitly opt out. |

## 5. How to Defend Your AI Supply Chain (Visual Diagram)

```mermaid
flowchart LR
    S["1. Vet Sources, Licenses & T&Cs"] --> B["2. Track Inventory (SBOM / AI-BOM)"]
    B --> V["3. Verify Integrity (Hashes + Signatures)"]
    V --> RT["4. Red-Team & Eval Before Deploy"]
    RT --> D["5. Patch, Monitor & Encrypt Edge Models"]
```

### Key OWASP Prevention & Mitigation Strategies

1. **Vet suppliers, datasets & T&Cs:** Only use trusted providers; regularly re-check privacy policies, opt-out settings, and security posture.
2. **Apply OWASP A06:2021 controls:** Scan dependencies for CVEs, patch promptly, and protect dev/fine-tuning machines that touch sensitive data.
3. **Maintain an SBOM / AI-BOM (CycloneDX):** Keep a machine-readable, up-to-date inventory of packages, models, datasets, and **licenses** (track commercialization restrictions).
4. **Verify provenance & file integrity:** Pull models only from verifiable sources; pin exact commits/versions and check **SHA-256 hashes & code/model signatures**.
5. **Audit collaborative merge/conversion tools:** Monitor automated model pipelines (e.g., `HuggingFace SF_Convertbot Scanner`).
6. **Red-team before adopting a third-party model:** Don't trust public leaderboard scores alone—models can be fine-tuned to game benchmarks. Test against *your* real use cases.
7. **Run anomaly & poisoning checks:** Add robustness tests to MLOps pipelines (ties directly into **LLM04: Data and Model Poisoning**).
8. **Enforce patching & edge protection:** Stay on maintained model/API versions; for on-device models, encrypt model weights and use vendor attestation APIs.

## 6. Practical Check Snippet (CI / Model Integrity Check)

A simple Python check to verify a downloaded model file matches its expected SHA-256 hash before your app loads it (preventing silent tampering or swapped files):

```python
import hashlib
from pathlib import Path

def verify_model_sha256(file_path: str, expected_sha256: str) -> None:
    hasher = hashlib.sha256()
    with Path(file_path).open("rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            hasher.update(chunk)
    actual = hasher.hexdigest()
    if actual != expected_sha256.lower():
        raise ValueError(
            f"Integrity check failed for {file_path}! Expected {expected_sha256}, got {actual}"
        )

# Example in startup / CI pipeline before loading weights
# verify_model_sha256("models/model.safetensors", "<pinned-sha256-from-verified-release>")
```

*Pair this with lockfiles (`uv.lock` / `poetry.lock` / `requirements.txt` with hashes) and dependency scanning (e.g., `pip-audit`, Dependabot) in GitHub Actions.*

## 7. How to Evaluate & Audit Supply Chain Risk (Evals Lens)

- **Dependency & License Audit:** Zero critical CVEs in ML packages; every model/dataset license allows your intended use (e.g., commercial vs. research-only).
- **Artifact Provenance:** Every model in production has a pinned version/commit hash, verified SHA-256 checksum, and recorded source URL in your AI-BOM.
- **Targeted Backdoor Red-Teaming:** Test third-party models/LoRA adapters on domain-specific edge cases (not just general benchmarks) before deploying.
- **Vendor Policy Check:** Confirm whether your LLM API provider trains on your prompts/logs by default and document the opt-out setting.

## 8. Related Framework (MITRE ATLAS)

- **ML Supply Chain Compromise** (`AML.T0040`) — Targeting dependencies, model repositories, datasets, and ML infrastructure across the lifecycle.

## 9. Reference Links (Deep Reading)

### Primary Source & Standards
- [OWASP LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/) — Official vulnerability page and mitigation checklist.
- [OWASP A06:2021 — Vulnerable and Outdated Components](https://top10.owasp.org/2021/A06_2021-Vulnerable_and_Outdated_Components/) — Baseline dependency hygiene and patching standard.
- [OWASP CycloneDX (SBOM & ML-BOM Standard)](https://owasp.org/projects/cyclonedx) — Open standard (`ECMA-424`) for software and AI/ML Bills of Materials.
- [Authoritative Guide to AI/ML-BOM (CycloneDX PDF)](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-AI-ML-BOM-en.pdf) — Deep guide to documenting models, datasets, and provenance.

### Real-World Attacks & Research
- [PoisonGPT: How We Hid a Lobotomized LLM on Hugging Face (Mithril Security)](https://blog.mithrilsecurity.io/poisongpt-how-we-hid-a-lobotomized-llm-on-hugging-face-to-spread-fake-news/) — Classic demo of surgical weight tampering (ROME) bypassing trust.
- [HiddenLayer Uncovers Critical Security Flaw on Hugging Face (Safetensors Conversion Hijack)](https://www.prnewswire.com/news-releases/hiddenlayer-uncovers-critical-security-flaw-on-hugging-face-302067618.html) — Summary of the model format-conversion bot hijack.
- [LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory (arXiv:2401.16603)](https://arxiv.org/abs/2401.16603) — Academic paper on GPU memory leakage (`CVE-2023-4969`).
- [LeftoverLocals Technical Write-Up (Trail of Bits)](https://blog.trailofbits.com/2024/01/16/leftoverlocals-listening-to-llm-responses-through-leaked-gpu-local-memory/) — Practical breakdown and mitigations for shared GPU environments.
- [Removing RLHF Protections in GPT-4 via Fine-Tuning (arXiv:2311.05553)](https://arxiv.org/abs/2311.05553) — Shows how cheap fine-tuning can strip away safety alignment.

## 10. Quick Self-Check

- [ ] Why is a **Model Card** alone not enough to prove a model is safe to use?
- [ ] What's the difference between a regular **SBOM** and an **AI/ML-BOM**?
- [ ] Why can't you rely *only* on public leaderboard scores when picking a third-party model from Hugging Face?
- [ ] What happened with **PoisonGPT** and **fake WizardLM** models?
