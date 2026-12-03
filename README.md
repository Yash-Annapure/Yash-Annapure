# Yash Annapure

I'm in the third semester of an M.Sc. in Applied Data Science and AI at SRH Hochschule Heidelberg. I build LLM agents that keep a person in the loop, and then I test whether their output holds up. A lot of it runs on local models (vLLM, Ollama), and three of my projects talk to their tools over MCP.

Looking for a Werkstudent role or internship in Germany, or a company Master's thesis from April 2027.

[LinkedIn](https://www.linkedin.com/in/yashannapure/) · [Hugging Face](https://huggingface.co/YashAnnapure) · annapureyash@gmail.com

## FlawMark

<a href="https://github.com/Yash-Annapure/FlawMark"><img src="https://raw.githubusercontent.com/Yash-Annapure/FlawMark/main/docs/figures/proposals_look_everyday.png" width="100%" alt="Objects found and outlined from label names alone, in everyday photos (FlawMark experiment)"></a>

An image annotation app where the AI does the slow part. Click an object and SAM 2.1 draws the outline, DINOv2 suggests the label from what you've already saved, and the result exports to COCO or YOLO.

It comes with its own timed test. On 20 everyday photos, labelling with AI help took 9.4 s per object instead of 27.5 s, at the same accuracy. On small industrial defects it needed 2.5× fewer clicks but saved no time. That gap is what I'm working on: I want FlawMark to become an open-source annotation tool for defect inspection on production lines.

## Also built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Yash-Annapure/Tri-Scout"><img src="https://raw.githubusercontent.com/Yash-Annapure/Tri-Scout/main/Project_Documentation/Cline_2.png" width="100%" alt="A Cline agent calling Tri-Scout over MCP"></a>
<p><b><a href="https://github.com/Yash-Annapure/Tri-Scout">Tri-Scout</a></b><br>
Scans lockfiles against NVD, CISA KEV and OSV.dev and triages each match with a trained model instead of dumping a list. A Cline agent on a local Qwen2.5-14B calls it over MCP. 223 tests.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Yash-Annapure/TenderFlow"><img src="https://github.com/user-attachments/assets/408d0256-35f7-41f5-8cf3-1deebe30c329" width="100%" alt="TenderFlow review screen with confidence scores and gap flags"></a>
<p><b><a href="https://github.com/Yash-Annapure/TenderFlow">TenderFlow</a></b><br>
A LangGraph agent drafts each section of a tender response, then stops until a person has reviewed it. Built in two days at Q-Hack 2026.</p>
</td>
</tr>
<tr>
<td colspan="2">
<a href="https://github.com/Yash-Annapure/Sentinel-1-Radar-Land-Cover-Segmentation"><img src="https://raw.githubusercontent.com/Yash-Annapure/Sentinel-1-Radar-Land-Cover-Segmentation/main/docs/figures/fig8b_kakhovka_strip.png" width="100%" alt="The Kakhovka reservoir draining after the dam was destroyed in June 2023, mapped from radar alone"></a>
<p><b><a href="https://github.com/Yash-Annapure/Sentinel-1-Radar-Land-Cover-Segmentation">Sentinel-1 land cover</a></b><br>
Monthly land-cover maps from radar alone, so clouds don't matter. Above: the Kakhovka reservoir draining after the dam was destroyed in June 2023. On 14 sites the model never saw, mIoU 0.481.</p>
</td>
</tr>
</table>

Smaller ones: [mcpay](https://github.com/Yash-Annapure/MCP-Marketplace) (co-authored; agents pay per call for MCP tools, in USDC on Algorand) · [Market Intelligence Agent](https://github.com/Yash-Annapure/AI-CEO-Strategic-Intelligence-Agent-) (a ReAct agent with 7 tools on a local 3B model) · [Study Advisor](https://github.com/Yash-Annapure/Multi-Agent-RAG-Study-Advisor) (a router over four RAG agents) · [Job Assistant](https://github.com/Yash-Annapure/job-assistant) (CV-to-job matching with Gemini)

<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,react,docker,postgres,supabase,githubactions" alt="Python, PyTorch, scikit-learn, FastAPI, React, Docker, PostgreSQL, Supabase, GitHub Actions">
