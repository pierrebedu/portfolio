# Portfolio
---

## GitHub scanning agent

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/pierrebedu/sido_github_scanning_bot) \
Production LLM agent I built at CATIE. Every Tuesday morning it checks that READMEs exist and are clear, then emails the owner a suggested rewrite when they are missing or hard to understand.

## GAIA Agent
[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/pierrebedu/GAIA_Agents) \
Agent I built to finish multi-step work from documents, audio, video, and the web, such as reports, invoice extraction, and competitor research. I evaluate it on the GAIA benchmark and trace failures in Langfuse.

## RAG/Agents architecture

GenAI architecture I am building: modular, Docker-based, and cloud-agnostic, so pieces can be reused across projects.
Tool-calling retries on failure, and CI/CD ships a change only when benchmark scores go up.
== work in progress ==

## QAmemBERT

[![View on Hugging Face](https://huggingface.co/datasets/huggingface/badges/resolve/main/model-on-hf-md.svg)](https://huggingface.co/CATIE-AQ/QAmembert)

QAmemBERT is a French extractive QA model, and it leads the public benchmarks. \
It ships in two sizes ([base](https://huggingface.co/CATIE-AQ/QAmembert) and [large](https://huggingface.co/CATIE-AQ/QAmembert-large)), both open on Hugging Face.

I built the datasets and the fine-tuning scripts, and I ran the POC evaluation with [Loïck Bourdois](https://lbourdois.github.io/) and [Boris Albar](https://fr.linkedin.com/in/boris-albar).

---

## Multimodal RAG pipeline

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/catie-aq/multimodal_RAG_with_VLMs) \
My multimodal RAG reads PDFs page by page, so there is no brittle parser, and it runs locally.

I fine-tuned a vision-language model (Idefics3) in French. \
I also fine-tuned a ColPali-style embedding model for retrieval.



---
## Realtime object detection with a camera

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/pierrebedu/experiment_k) \
Realtime object detection on a live camera, on CPU. I took it from dataset and training to a FastAPI service, with unit tests, shipped as Docker or systemd.


---

## Scoring app with explainability
A scoring app I built for a client. This copy is here to try. \
[app here!](https://scoring-app-km5j.onrender.com)\
Gradient boosting predicts whether a quotation will succeed, and SHAP shows what drives each score. \
The free host takes about five minutes to wake up.

--- 

## Quantization pipeline

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/catie-aq/infere-anything-FAST) \
A pipeline I built to quantize any ONNX model to FP16 or INT8 and run inference much faster. 

---

## Efficient ML/DL presentation
[View the PDF presentation](https://github.com/pierrebedu/portfolio/blob/main/techintome_efficientML_public_version.pdf) \
A 2023 workshop I gave to data scientists, data engineers, and developers on efficient ML and deep learning. \
The slides stay light so the room does the thinking. \

A live guessing game keeps people with me.

---

