<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0a,100:ff6b35,50:00d4ff&height=180&section=header&text=alis%20·%20softmaxxer101&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Inference%20Engineer%20%7C%20LLM%20Serving%20Systems&descAlignY=60&descSize=18)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00D4FF&center=true&vCenter=true&width=900&lines=Building+LLM+inference+systems+from+first+principles;Paged+KV-cache+%E2%80%A2+Continuous+batching+%E2%80%A2+Serving+engines;Agentic+workloads+%E2%80%A2+Admission+control+%E2%80%A2+Production+gateways;From+RTX+3050+to+dual+RTX+5090s)](https://git.io/typing-svg)

</div>

---

<div align="center">

**Inference systems engineer** focused on attention mechanisms, memory management, and high-performance serving.  
I re-implement papers in pure PyTorch, build custom engines, and stress-test production patterns until the numbers make sense.

[![Portfolio](https://img.shields.io/badge/Portfolio-Inference%20Journal-00d4ff?style=for-the-badge&logo=githubpages)](https://softmaxxer101.github.io/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-ff6b35?style=for-the-badge&logo=huggingface)](https://huggingface.co/softmaxxer101)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/softmaxxer101)

</div>

---

## About

I build and re-implement LLM inference systems. The work spans the full stack of serving:

- Attention internals (MHA, GQA, MLA, PagedAttention from the paper)
- Memory management (KV-cache, block tables, fragmentation)
- Serving engines (custom vLLM-style engine + deep dives into vLLM internals)
- Production patterns (admission control, bounded queues, SLAs, timeouts, observability)
- Agentic workloads (multi-turn tool-calling traces, prefix caching, scaling behavior)

Local experiments run on a 6 GiB GPU. Larger scale (up to 27B NVFP4) is done on rented dual RTX 5090s. Every project is measured, documented, and open-sourced with the reasoning attached.

Currently open to **inference engineer / inference systems** roles.

---

## Featured Work

<div align="center">

| Project | What it is | Link |
|---------|------------|------|
| **Agentic Serving Lab** | Progressive study of agentic workloads: custom harness → Trie reproduction → 27B NVFP4 on dual RTX 5090s. TTFT, inter-token latency, cache reuse, scheduling, multi-GPU. | [Repo](https://github.com/softmaxxer101/agentic-serving) · [Interactive](https://softmaxxer101.github.io/agentic-serving/phase-2/index.html) |
| **Inference Gateway** | FastAPI gateway in front of vLLM: concurrency limits, bounded queues, queue deadlines, upstream timeouts, JSONL logs, Prometheus metrics, SLA-aware admission. | [Repo](https://github.com/softmaxxer101/inference_gateway) · [Site + Blogs](https://softmaxxer101.github.io/inference_gateway/) |
| **vLLM Workbench** | Local studio: supervise a real vLLM engine, streaming chat, parameter sweeps, live telemetry (TTFT, throughput, KV-cache, VRAM). | [Repo](https://github.com/softmaxxer101/vllm-workbench) |
| **Custom Inference Engine** | vLLM-style engine built from first principles (paged KV-cache, continuous batching, scheduler). Runs end-to-end. | [Repo](https://github.com/softmaxxer101/qwenchana) |
| **Papers → PyTorch** | PagedAttention, DeepSeek MLA, sparse attention, manual KV-cache, GQA/MHA forward passes — measured against dense baselines. | [deepseek-mla](https://github.com/softmaxxer101/deepseek-mla) · [kv-cache](https://github.com/softmaxxer101/kv-cache) |

</div>

---

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-Serving-000000?style=flat-square&logo=nvidia&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-GPUs-76B900?style=flat-square&logo=nvidia&logoColor=white)

</div>

**Core areas**: PagedAttention · Continuous batching · KV-cache management · Speculative decoding · CUDA graphs · Tensor parallelism · Admission control · Queueing theory · Observability (Prometheus, JSONL) · Agentic trace replay

---

## GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=softmaxxer101&show_icons=true&theme=radical&hide_border=true&bg_color=0a0a0a&title_color=00d4ff&icon_color=ff6b35&text_color=ffffff)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=softmaxxer101&layout=compact&theme=radical&hide_border=true&bg_color=0a0a0a&title_color=00d4ff&text_color=ffffff)

</div>

---

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&pause=800&color=FF6B35&center=true&vCenter=true&width=700&lines=One+GPU.+A+lot+of+paper.;Every+bar+is+a+day+I+studied.;Open+to+inference+systems+work.)](https://git.io/typing-svg)

**Say hi** if you're building inference systems or hiring.

[Portfolio](https://softmaxxer101.github.io/) · [GitHub](https://github.com/softmaxxer101) · [Hugging Face](https://huggingface.co/softmaxxer101) · [LinkedIn](https://www.linkedin.com/in/softmaxxer101)

</div>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0a,100:00d4ff,50:ff6b35&height=120&section=footer)
Why this works
Heavy animations: waving capsule-render headers/footers + two typing SVGs (roles cycle continuously).
Professional: clean structure, real project summaries with links, measured work emphasized, no fluff.
Eye-catching: dark theme with cyan/orange accents that match your existing aesthetic and avatar.
Inference-engineer specific: highlights the exact things that matter (paged KV-cache, continuous batching, agentic scaling, admission control, paper-to-code).
You can tweak the colors, add more project rows, or swap in a custom SVG later if you want even heavier effects. Paste it into the special softmaxxer101/softmaxxer101 repo and your profile will stop looking dry.





65 sources

