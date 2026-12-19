# Training a model and putting it online

Our app server has 4 CPUs, 8 GB of RAM and no GPU, and every group's app shares it. One training run there would slow every app down for hours, and it still wouldn't have a GPU. So we split the work:

- **Train** on Colab or Kaggle, which give you a free GPU.
- **Store** the trained weights on Hugging Face Hub, not in git.
- **Serve** a small, CPU-friendly copy of the model on our Coolify (see [deploy-on-coolify.md](deploy-on-coolify.md)).

## House rules

- No training on `asumics-apps`. Not even "just a few epochs". Fine-tuning counts.
- A model app starts at a 1 GB memory limit and 1 CPU (both under **Resource Limits** in the app's settings). Ask in the group chat before going to 2 GB. Nothing goes above 2 GB.
- Weights, checkpoints and datasets never go in the repo. If your repo was set up with [repo-setup.md](repo-setup.md), its secrets check blocks them.
- If one prediction takes more than a couple of seconds on the server, the model is too big for it. Use a smaller one (see step 3).

## 1. Train on a free GPU

- **Kaggle notebooks:** about 30 GPU hours a week per account, and sessions run up to 12 hours. Datasets you upload to Kaggle stay there between sessions. Turn on the GPU under **Settings → Accelerator**.
- **Google Colab:** quicker to start, but Google doesn't publish its free limits, and idle sessions get cut off. Save checkpoints to Google Drive or the Hub as you go, not only at the end.

Each person in the group has their own quota, so take turns running long jobs.

## 2. Put the weights on Hugging Face Hub

Make a free account and a model repo (private is fine). Push from the notebook:

```python
from huggingface_hub import HfApi
HfApi().upload_file(path_or_fileobj="model.onnx", path_in_repo="model.onnx",
                    repo_id="<you>/<group>-model", token="<write token>")
```

Put the token in Kaggle's **Add-ons → Secrets** or Colab's **Secrets** panel (the key icon), never in the notebook itself. Each new upload is a new version, so you can always go back.

Big datasets can live there too (a dataset repo), or on Kaggle.

## 3. Make it small enough for a CPU

- Pick the small version of your architecture: YOLO `n` or `s`, MobileNet or EfficientNet-B0, DistilBERT instead of BERT. Check its accuracy on your test set before you decide it's not good enough.
- Export to ONNX and run it with ONNX Runtime. It's usually faster on a CPU than plain PyTorch, and the image is far smaller.
  - PyTorch: `torch.onnx.export(model, example_input, "model.onnx")`
  - Ultralytics YOLO: `model.export(format="onnx")`
- If it's still slow, quantise it to 8-bit: `onnxruntime.quantization.quantize_dynamic("model.onnx", "model.int8.onnx")`. Rerun your test set after, since quantising can cost some accuracy.

If you must serve with PyTorch, install the CPU-only build (`pip install torch --index-url https://download.pytorch.org/whl/cpu`). The default build brings in the GPU libraries and adds gigabytes to the image.

## 4. Serve it on Coolify

Deploy it like any other app ([deploy-on-coolify.md](deploy-on-coolify.md)), with these extras:

- The app downloads the weights from the Hub when it starts. In code: `hf_hub_download("<you>/<group>-model", "model.onnx")`.
- Environment variables:
  - `HF_TOKEN`: a **read** token, only needed if the model repo is private.
  - `HF_HOME=/models`: where the download is kept.
  - `OMP_NUM_THREADS=1`: one thread to match your one CPU. Without it the runtime starts a thread per core and fights other apps.
- **Persistent Storage** (in the app's settings): add a volume mounted at `/models`. Then a restart doesn't download the model again.
- Load the model once when the app starts, not on every request.

## When it breaks

| What you see | Usually means |
| --- | --- |
| Container restarts, exit code `137` | Out of memory. The model plus the runtime is bigger than your limit. Quantise it, use a smaller model, or ask for 2 GB. |
| First request takes ages, later ones are fine | The model loads on the first request. Load it at startup instead. |
| Every request is slow | Too big for a CPU. Go back to step 3. |
| `401` or `404` downloading from the Hub | Wrong repo name, or the repo is private and `HF_TOKEN` is missing or has no read access. |
| Build takes forever, image is several GB | GPU build of PyTorch. Use ONNX Runtime or the CPU-only build. |

## Prompt: make my model servable

Paste everything below the line into Claude Code (or any coding assistant) in your repo, after you've trained the model and pushed it to the Hub.

---

Turn my trained model into a small web service that runs on a CPU-only server with a 1 GB memory limit and 1 CPU. Read the code first to find how the model is built, loaded and called, and what the input and output look like.

INPUTS
- Hugging Face model repo and file: <you>/<group>-model, model.onnx (or the checkpoint file if it isn't exported yet)
- What a request sends (image upload, text, JSON fields):
- What it should return:

1. If the model isn't ONNX yet, write `scripts/export_onnx.py` that exports it, and check that the ONNX output matches the original model on 5 test inputs (same top class, or numbers within a small tolerance). Report both outputs.
2. Write the service with FastAPI and ONNX Runtime (CPU). It downloads the model from the Hub at startup with `hf_hub_download`, loads it once, and has `POST /predict` and `GET /health`. It does the same preprocessing as training (resize, normalise, tokenise). Find that in the training code and copy it exactly.
3. Read `HF_TOKEN` and `PORT` from the environment, listen on `0.0.0.0`, and set ONNX Runtime to one thread.
4. Add a `Dockerfile` on a slim Python image with no PyTorch in it unless it's needed at runtime (if it is, use the CPU-only build), and a `.dockerignore` that keeps out data, checkpoints, notebooks and `.git`.
5. Build and run it locally with `--memory=1g --cpus=1`. Send 5 real test inputs, report the answers and how long each took, and the container's peak memory (`docker stats`).
6. Add a "Deploying" section to the README: every environment variable (name, what it's for, an example with no real secret), the port, and that `/models` needs a persistent volume.

If it doesn't fit in 1 GB or a prediction takes over 2 seconds, stop and tell me the numbers and what you'd cut (quantising, a smaller model). Don't change the model's weights or how it predicts.

---

## Past models

Add a row when your model goes live, as a PR here.

| Date | Group | Model | Address | Size, memory, time per prediction | Notes |
| --- | --- | --- | --- | --- | --- |
