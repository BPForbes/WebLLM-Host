# webllm-host

This repository hosts one [WebLLM](https://github.com/mlc-ai/web-llm) model on GitHub Pages, so that a portfolio site can load it in the browser.

No model files are committed here. The [Publish model](.github/workflows/publish-model.yml) workflow downloads them from Hugging Face and publishes them. It runs on changes to the workflow or the `site` folder on `main`, and can be run by hand from the Actions tab.

## Model and license

The model is [Qwen2.5-Coder-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct).

- **Authors:** Qwen
- **Converted for browsers by:** MLC (mlc-ai), as [Qwen2.5-Coder-1.5B-Instruct-q4f32_1-MLC](https://huggingface.co/mlc-ai/Qwen2.5-Coder-1.5B-Instruct-q4f32_1-MLC)
- **License:** Apache 2.0 (see [LICENSE](LICENSE))

## Changing the model

Edit these two values under `env` at the top of `.github/workflows/publish-model.yml`, then merge the change into `main`:

- `MODEL_REPO`: the Hugging Face repository of an MLC-format model.
- `MODEL_REVISION`: the full commit hash of that repository to publish.

Also check the following, which are specific to the current model:

- The workflow expects `params_shard_0.bin` to `params_shard_29.bin`. Change that range in the "Check the build folder" step to match the new model.
- The run fails if the built site is over 950 MB.
- Update the model name, authors, links and license in this file, `site/index.html` and `LICENSE`.
