<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:050505,100:ff5e00,40:00e5ff&height=200&section=header&text=alis%20%C2%B7%20softmaxxer101&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Inference%20Engineer%20%7C%20LLM%20Serving%20Systems&descAlignY=65&descSize=20&descAlign=50)

[![Portfolio](https://img.shields.io/badge/Inference%20Journal-Portfolio-00e5ff?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=0a0a0a)](https://softmaxxer101.github.io/)
[![X](https://img.shields.io/badge/@import__alis-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/import_alis)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-ff5e00?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/softmaxxer101)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1200&color=00E5FF&center=true&vCenter=true&width=950&lines=Building+LLM+inference+systems+from+first+principles;Paged+KV-cache+%E2%80%A2+Continuous+batching+%E2%80%A2+Serving+engines;Agentic+workloads+%E2%80%A2+Disaggregated+serving+%E2%80%A2+Blackwell+optimizations;From+laptop+GPUs+to+single+B300+and+beyond)](https://git.io/typing-svg)

</div>

---

<div align="center">

**Inference systems engineer** focused on attention, memory management, and high-performance serving.  
I re-implement papers, build engines, and measure production patterns until the numbers hold.

</div>

---

## Recent Work

<div align="center">

| Experiment | Focus | Link |
|------------|-------|------|
| **DeepSeek-V4-Flash-NVFP4 on single B300** | 168 GB model on one Blackwell B300. Concurrency vs TTFT trade-offs, GVR, KV block sizes, kernel profiling. Co-authored with @yur_o_0. | [Blog PDF](https://softmaxxer101.github.io/B300-DeepSeek-V4-Optimization/new-b300-deepseek-blog.pdf) |
| **NVIDIA Dynamo Architecture** | Distributed inference, disaggregated serving, KV-aware routing, request lifecycle, and observability. Co-authored with @yur_o_0. | [Paper PDF](https://softmaxxer101.github.io/dynamo-architecture/dynamo-architecture.pdf) |
| **Agentic Serving Lab** | Progressive scaling: custom harness → Trie → Qwen3.8-27B-NVFP4 on dual RTX 5090s. | [Repo](https://github.com/softmaxxer101/agentic-serving) · [Interactive](https://softmaxxer101.github.io/agentic-serving/phase-2/index.html) |

</div>

---

## Core Projects

<div align="center">

| Project | What it is | Link |
|---------|------------|------|
| **Inference Gateway** | FastAPI + vLLM gateway: bounded queues, deadlines, upstream timeouts, SLA-aware admission, JSONL + Prometheus. | [Repo](https://github.com/softmaxxer101/inference_gateway) · [Site](https://softmaxxer101.github.io/inference_gateway/) |
| **vLLM Workbench** | Local studio for a real vLLM engine: streaming, sweeps, live TTFT/throughput/KV/VRAM telemetry. | [Repo](https://github.com/softmaxxer101/vllm-workbench) |
| **Custom Inference Engine** | vLLM-style engine from first principles (paged KV-cache, continuous batching, scheduler). | [Repo](https://github.com/softmaxxer101/qwenchana) |
| **Papers → PyTorch** | PagedAttention, DeepSeek MLA, sparse attention, manual KV-cache, GQA/MHA — measured. | [deepseek-mla](https://github.com/softmaxxer101/deepseek-mla) · [kv-cache](https://github.com/softmaxxer101/kv-cache) |

</div>

---

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-000000?style=flat-square&logo=nvidia&logoColor=76B900)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Blackwell](https://img.shields.io/badge/Blackwell-B300%20%2F%205090-76B900?style=flat-square&logo=nvidia&logoColor=white)

</div>

**Focus**: PagedAttention · Continuous batching · KV-cache · Speculative decoding · CUDA graphs · Disaggregated serving · Admission control · Observability · Agentic traces · NVFP4 / Blackwell

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=softmaxxer101&show_icons=true&theme=radical&hide_border=true&bg_color=050505&title_color=00e5ff&icon_color=ff5e00&text_color=ffffff&border_color=111111)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=softmaxxer101&layout=compact&theme=radical&hide_border=true&bg_color=050505&title_color=00e5ff&text_color=ffffff)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=900&color=FF5E00&center=true&vCenter=true&width=800&lines=One+GPU.+A+lot+of+paper.;Every+bar+is+a+day+I+studied.;Open+to+inference+systems+roles.)](https://git.io/typing-svg)

**Portfolio** · [softmaxxer101.github.io](https://softmaxxer101.github.io/)  
**X** · [@import_alis](https://x.com/import_alis)  
**Hugging Face** · [softmaxxer101](https://huggingface.co/softmaxxer101)

</div>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:050505,100:00e5ff,50:ff5e00&height=140&section=footer&animation=fadeIn)
