# NLP Activity: BERT, GPT, and Text-GAN Comparison

## Overview

This repository contains a Natural Language Processing activity comparing three model variants:

1. BERT for emotion classification
2. DistilGPT-2 for controlled text generation
3. Text-GAN for adversarial synthetic text generation

The activity was completed in Google Colab using Python, Hugging Face Transformers, Hugging Face Datasets, PyTorch, TensorFlow/Keras, and standard NLP evaluation metrics.

## Dataset

Dataset used: dair-ai/emotion

Dataset repository link:
https://huggingface.co/datasets/dair-ai/emotion

The dataset contains English text samples labeled with emotion categories such as sadness, joy, love, anger, fear, and surprise.

## Models Used

### BERT Variant

The BERT variant used bert-base-uncased for emotion classification. It was evaluated using precision, recall, and F1-score.

### GPT Variant

The GPT variant used DistilGPT-2 for causal language modeling and controlled text generation. It was evaluated using perplexity, BLEU, and ROUGE.

### Text-GAN Variant

The Text-GAN variant used a lightweight generator and discriminator architecture. The discriminator was evaluated using accuracy, precision, recall, and F1-score. The generator was evaluated using BLEU and ROUGE.

## Results Files

This repository includes:

- ACT4_PASTIU.ipynb
- performance_matrix.csv
- generated_samples.txt
- gan_training_history.csv
- references.txt

## Summary of Results

The BERT model was used for the classification task, GPT was used for text generation, and Text-GAN was used to demonstrate adversarial text generation. The results showed that each model had different strengths depending on its purpose. BERT was more suitable for classification, GPT was more suitable for natural text generation, and Text-GAN trained quickly but struggled with high-quality discrete text generation.

## References

Hugging Face. (n.d.). dair-ai/emotion. Hugging Face Datasets. https://huggingface.co/datasets/dair-ai/emotion

Hugging Face. (n.d.). BERT. Hugging Face Transformers Documentation. https://huggingface.co/docs/transformers/en/model_doc/bert

Hugging Face. (n.d.). Causal language modeling. Hugging Face Transformers Documentation. https://huggingface.co/docs/transformers/en/tasks/language_modeling

Goodfellow, I. J., Pouget-Abadie, J., Mirza, M., Xu, B., Warde-Farley, D., Ozair, S., Courville, A., & Bengio, Y. (2014). Generative adversarial networks. arXiv. https://arxiv.org/abs/1406.2661

Yu, L., Zhang, W., Wang, J., & Yu, Y. (2017). SeqGAN: Sequence generative adversarial nets with policy gradient. arXiv. https://arxiv.org/abs/1609.05473
