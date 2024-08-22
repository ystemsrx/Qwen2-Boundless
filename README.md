[中文](README.zh.md)

# Qwen2-Boundless

Qwen2-Boundless is a fine-tuned variant of Qwen2-1.5B-Instruct for research on Chinese-language conversational generation. The project explores model responses across everyday queries and sensitive topics. The model weights and model card are available on [Hugging Face](https://huggingface.co/ystemsrx/Qwen2-Boundless).

## Model and data

The model was fine-tuned with [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) on primarily Chinese instruction data, including a [dataset of sensitive prompts](https://huggingface.co/datasets/ystemsrx/Bad_Data_Alpaca) and material adapted from [SecGPT](https://github.com/Clouditera/SecGPT). This repository provides an [abridged dataset](Datasets/bad_data-Abridged.json).

## Inference examples

- [Basic inference](basic_usage.py)
- [Multi-turn conversation](continuous_conversation.py)
- [Streaming generation](streamed_output.py)

## Intended use and limitations

This checkpoint is intended for research and evaluation in controlled environments. Some training examples cover violence, sexually explicit material, and unlawful conduct. The model can generate harmful or inaccurate responses. Review generated text before using it in downstream applications.

## License

Distributed under the [Apache 2.0 License](LICENSE).
