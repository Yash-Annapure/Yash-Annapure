# Hi, I'm Yash

M.Sc. student in Applied Data Science and AI at SRH Hochschule Heidelberg (grade 1.7, graduating September 2027). I build LLM agents and the tools around them (RAG, MCP, local model serving), and computer vision apps that measure whether the AI actually saves people time.

Open to Werkstudent roles and internships in AI engineering in Germany, and to a company Master's thesis from April 2027.

## Building in the open: FlawMark

[FlawMark](https://github.com/Yash-Annapure/FlawMark) is a web app for annotating images with exact outlines while AI models help. Click or drag a box to get an outline (SAM 2.1), get label suggestions learned from your own saved examples (DINOv2), find objects from your label names (Grounding DINO), and export to COCO or YOLO. It runs with Docker on a GPU or a CPU.

Its built-in timed test compares manual and AI-assisted labelling on your own images. On 20 everyday photos, AI assistance made each object 2.9× faster to label (9.4 s vs 27.5 s) at the same accuracy. On small industrial defects it took 2.5× fewer clicks, but saved no time yet.

The plan is to grow FlawMark into an open-source annotation tool for defect inspection on factory and production lines. Small, faint defects are the hardest case for click-to-outline, so that is where the work goes next. Issues and ideas are welcome.

## Selected projects

| Project | What it does |
|---|---|
| [Tri-Scout](https://github.com/Yash-Annapure/Tri-Scout) | Scans Python and npm lockfiles against NVD, CISA KEV and OSV.dev, and triages each match with a trained model and SHAP explanations. A coding agent (Cline on a local Qwen2.5-14B served with vLLM) calls it through an MCP server. 223 tests at about 94% coverage; a full scan takes about 3.5 s offline. |
| [TenderFlow](https://github.com/Yash-Annapure/TenderFlow) | LangGraph agent that drafts tender responses from a pgvector knowledge base and pauses for human review, with state checkpointed in Postgres. The Claude model is chosen per document type, and a three-layer guard blocks unverifiable numbers at ingestion. Built at Q-Hack 2026. |
| [mcpay](https://github.com/Yash-Annapure/MCP-Marketplace) | Co-authored payment layer for AI agents: a gateway that puts any MCP server behind x402 payments (USDC on Algorand), agent-side spend caps, Ed25519 attestation, and a Claude agent demo that finds and pays for tools. |
| [Sentinel-1 land cover](https://github.com/Yash-Annapure/Sentinel-1-Radar-Land-Cover-Segmentation) | U-Net (ResNet-50) that turns Sentinel-1 radar into twelve monthly land-cover maps. mIoU 0.481 on 14 holdout sites it never saw; dataset and weights on Hugging Face. |
| [Market Intelligence Agent](https://github.com/Yash-Annapure/AI-CEO-Strategic-Intelligence-Agent-) | LangGraph ReAct agent with 7 tools on a local Qwen2.5-3B (Ollama), working over news and Reddit data in ChromaDB, with sentiment and topic classification and a Streamlit dashboard. |

Also: [Multi-Agent RAG Study Advisor](https://github.com/Yash-Annapure/Multi-Agent-RAG-Study-Advisor) (a router over four RAG agents, each answering from its own documents) and [Job Assistant](https://github.com/Yash-Annapure/job-assistant) (FastAPI, React and Gemini, with a hybrid CV-to-job match score).

## Now

- Deutsche Bank-affiliated case study at SRH Hochschule Heidelberg: fine-tuning a DeepSeek model on 164 SAS-to-Python examples, checking LLM output against Knowledge Graphs, and serving with vLLM (hard tasks down from about 140 s to 20 s).
- Cloud Computing course project: 19.4 million US flight records loaded into Google Cloud Storage and BigQuery.
- Learning Databricks, and German (A2).

## Tools

Python, SQL, JavaScript · LangGraph, LangChain, FastAPI, React, Streamlit · PyTorch, scikit-learn, NumPy · vLLM, Ollama, Hugging Face · PostgreSQL, pgvector, ChromaDB, Supabase · Docker, GitHub Actions, BigQuery, Google Cloud Storage

## Contact

[LinkedIn](https://www.linkedin.com/in/yashannapure/) · annapureyash@gmail.com
