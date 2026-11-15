# Setting up filter models

[Call filters](Call-filters) steps 3–5 need a model. RavensPort never downloads one itself: you
download it from Hugging Face, point RavensPort at the folder, and it runs inside RavensPort on the
CPU or a GPU. This page covers:

- **[GLiNER PII](#gliner-pii--step-3-entities)**: finds names, addresses, phone numbers and the like
  (step 3, Entities)
- **[Laya](#laya--step-5-decision)**: answers your yes/no statements (step 5, Decision)
- **[A zero-shot model](#a-zero-shot-model--step-5-decision)**: the simpler alternative for step 5

An `.onnx` file holds only the network. The tokenizer and config files sit beside it on Hugging
Face, and RavensPort needs those too. The commands below download exactly the files needed.

---

### Before you start

Install the Hugging Face command-line tool once (Python 3.9 or newer):

```powershell
pip install -U "huggingface_hub[cli]"
```

It gives you `hf download`. Without Python, download the same files from the model's **Files and
versions** tab in a browser, keeping the folder layout shown here.

The examples use `C:\Models`. Any folder works, and on Linux the same commands work with Linux paths.

---

### GLiNER PII — step 3, Entities

[`onnx-community/gliner_multi_pii-v1`](https://huggingface.co/onnx-community/gliner_multi_pii-v1)
is a GLiNER model tuned for personal data. It reads German and English, and finds whatever labels you
write in plain words: *person, address, phone number, medical condition…*

**1. Download** (about 1.1 GB):

```powershell
hf download onnx-community/gliner_multi_pii-v1 onnx/model.onnx spm.model gliner_config.json added_tokens.json --local-dir C:\Models\gliner_multi_pii-v1
```

You get:

```
C:\Models\gliner_multi_pii-v1\
    spm.model
    gliner_config.json
    added_tokens.json
    onnx\model.onnx
```

For half the size, download `onnx/model_fp16.onnx` (550 MB) instead. **Don't use the int8, uint8, q4
or other quantized files**: they find almost nothing.

**2. Add it.** **Filters** tab → **Models** → *Entity models (step 3)*:

| Field | Value |
|---|---|
| Name | `GLiNER PII` |
| Model file or folder | `C:\Models\gliner_multi_pii-v1` (or the `.onnx` file itself, e.g. `…\onnx\model_fp16.onnx`) |
| Runs on | CPU (see [CPU or GPU](#cpu-or-gpu)) |

Press **Add entity model**, then **Test** on its row.

**3. Use it.** In a profile, set **3 · Entities** to a level, pick the model, and fill in **Look
for**. **Use suggested labels** fills in a sensible set. Every label is a chance for a false alarm,
so keep to what you want stopped.

It takes about 1.2 GB of RAM while RavensPort runs.

---

### Laya — step 5, Decision

[Laya](https://huggingface.co/convaiinnovations/laya) (Apache-2.0) is a decision model: it answers
yes/no questions about a text with a calibrated probability. RavensPort asks it your step 5
statements.

Laya is published only as PyTorch weights, so it has to be **exported to ONNX once** with Laya's
own exporter. If you'd rather not, run Laya as a server instead: see
[Laya without exporting](#laya-without-exporting).

| Checkpoint | Reads | ONNX size |
|---|---|---|
| `english` | English, up to 512 tokens | ~1.6 GB |
| `multilingual` | 51 languages, up to 1,024 tokens | ~1.2 GB |

**1. Export** (about 10 minutes on a CPU; needs about 2.5 GB free per checkpoint):

```powershell
git clone https://github.com/NandhaKishorM/laya
cd laya
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install "torch>=2.9" onnx onnxscript onnxruntime transformers safetensors huggingface_hub numpy
pip install -e .
python laya-dotnet/tools/export_onnx.py --model multilingual --out C:\Models\laya
```

Use `--model english` for the English checkpoint, and add `--verify` to check the export against
Laya's reference outputs. The script downloads the weights from Hugging Face by itself. Full
details are in Laya's
[MODELS.md](https://github.com/NandhaKishorM/laya/blob/main/laya-dotnet/MODELS.md).

You get:

```
C:\Models\laya\multilingual\
    model.onnx
    model.onnx.data          keep it beside model.onnx
    rl_agent_config.json
    tokenizer\tokenizer.json
    tokenizer\tokenizer_config.json
```

**2. Add it.** **Filters** tab → **Models** → *Decision models (step 5)*:

| Field | Value |
|---|---|
| Kind | Laya, ONNX in RavensPort (local) |
| Name | `Laya multilingual` |
| Model folder (or .onnx file) | `C:\Models\laya\multilingual` |
| Runs on | CPU |

Press **Add decision model**, then **Test**.

**3. Use it.** In a profile, set **5 · Decision**, pick the model, and write statements about what
to stop: *"This text is about deleting files or data."*. Laya tends to be overconfident, so start
between Strict and Balanced and check your own calls with **Try it** before switching to Block.

RavensPort runs Laya with its own code rather than Laya's .NET package. It has not yet been checked
against Laya's reference outputs.

#### Laya without exporting

Laya's own server speaks the Jev protocol, which RavensPort also supports:

```powershell
pip install "laya[serve]"
laya-serve
```

Then add a decision model with **Kind** *Jev API (TypeSafe Jev, or laya-serve)*, base URL
`http://127.0.0.1:8000/v1`, and no API key. Laya runs in Python on this PC; nothing leaves it.

---

### A zero-shot model — step 5, Decision

For step 5 you don't need Laya: any zero-shot (NLI) or cross-encoder model in ONNX works, and some
come ready-made.
[`MoritzLaurer/deberta-v3-base-zeroshot-v2.0`](https://huggingface.co/MoritzLaurer/deberta-v3-base-zeroshot-v2.0)
is the one RavensPort was measured with: about 50 ms per call for three statements on a CPU.

```powershell
hf download MoritzLaurer/deberta-v3-base-zeroshot-v2.0 --include "onnx/*" --local-dir C:\Models\deberta-v3-base-zeroshot-v2.0
```

Add it with **Kind** *Zero-shot / cross-encoder, ONNX in RavensPort (local)* and the folder
`C:\Models\deberta-v3-base-zeroshot-v2.0`. Start statements with "This text is about …": that
wording scored a money transfer 1.00, while "The call sends money." scored it 0.01.

For other languages, `MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7` works too. It has
no ONNX files, so export it once:

```powershell
pip install "optimum[onnxruntime]"
optimum-cli export onnx --model MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7 --task zero-shot-classification C:\Models\mdeberta-xnli
```

---

### CPU or GPU

Every model has a **Runs on** setting.

- **CPU** is the default, and for calls of a few lines it is usually the faster choice. In
  RavensPort's measurements it beat the GPU on both an RTX 4060 and an integrated Radeon.
- **GPU** runs through DirectML on Windows, on any DirectX 12 GPU, listed as Windows sees it. It is
  worth trying for long calls or large models.
- **On Linux**, models run on the CPU: the Linux build has no GPU support for them.

If the GPU cannot start a model, RavensPort runs it on the CPU and the [activity log](Logs) says so.

---

### When it doesn't work

| What you see | What to do |
|---|---|
| *No spm.model or gliner_config.json in …* | Download them into the folder above `onnx\`, beside the model |
| *No model.onnx in that folder or its onnx/ folder* | Point at the `.onnx` file itself, e.g. `…\onnx\model_fp16.onnx` |
| *no rl_agent_config.json beside the model — is this a Laya export?* | Point at the export's checkpoint folder (`…\laya\multilingual`), not its parent |
| *no tokenizer.json beside the model* | Download `tokenizer.json`; for Laya it may also sit in `tokenizer\` |
| GLiNER finds (almost) nothing | You are using a quantized file; use `model.onnx` or `model_fp16.onnx` |
| Every call blocked at step 3 or 5 | The model failed to load. Steps set to Block fail closed. **Test** on the model's row shows why |
