[English](README.md)

# Qwen2-Boundless

Qwen2-Boundless 基于 Qwen2-1.5B-Instruct 微调，用于研究中文对话生成，涵盖日常问答和敏感主题。模型权重和模型卡已发布至 [Hugging Face](https://huggingface.co/ystemsrx/Qwen2-Boundless)。

## 模型与数据

本项目使用 [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) 微调模型，训练数据以中文指令为主，包括[敏感主题提示数据](https://huggingface.co/datasets/ystemsrx/Bad_Data_Alpaca)和从 [SecGPT](https://github.com/Clouditera/SecGPT) 整理的材料。仓库提供[精简版数据集](Datasets/bad_data-Abridged.json)。

## 推理示例

- [基础推理](basic_usage.py)
- [多轮对话](continuous_conversation.py)
- [流式生成](streamed_output.py)

## 适用范围与局限

本模型面向受控环境中的研究与评估。部分训练样例涉及暴力、露骨性内容和违法行为。模型可能生成有害或不准确的回答，建议在将生成内容用于下游应用前进行审核。

## 许可证

本项目采用 [Apache 2.0 许可证](LICENSE)。
