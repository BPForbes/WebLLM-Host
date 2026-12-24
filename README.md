# webllm-host

This repository hosts one [WebLLM](https://github.com/mlc-ai/web-llm) model on GitHub Pages, so that a portfolio site can load it in the browser.

No model files are committed here. The [Publish model](.github/workflows/publish-model.yml) workflow downloads them from Hugging Face and publishes them. It runs on changes to the workflow or the `site` folder on `main`, and can be run by hand from the Actions tab.

## Model and license

The model is [LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B).

- **Authors:** Liquid AI
- **Converted for browsers by:** MLC (mlc-ai), as [LFM3-1.7B-q4f32_1-MLC](https://huggingface.co/mlc-ai/LFM3-1.7B-q4f32_1-MLC)
- **License:** LFM Open License v1.0 (see [LICENSE](LICENSE)). It does not license commercial use by anyone with annual revenue of $10 million or more.

## Changing the model

Edit these two values under `env` at the top of `.github/workflows/publish-model.yml`, then merge the change into `main`:

- `MODEL_REPO`: the Hugging Face repository of an MLC-format model.
- `MODEL_REVISION`: the full commit hash of that repository to publish.

Also check the following, which are specific to the current model:

- The workflow expects `params_shard_0.bin` to `params_shard_31.bin`. Change that range in the "Check the build folder" step to match the new model.
- The run fails if the built site is over 995 MB. GitHub Pages limits a published site to 1 GB.
- Update the model name, authors, links and license in this file, `site/index.html` and `LICENSE`.
