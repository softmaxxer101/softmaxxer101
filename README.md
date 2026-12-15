<div align="center">

<a href="https://softmaxxer101.github.io/">
  <img src="https://img.shields.io/badge/PORTFOLIO-softmaxxer101.github.io-000000?style=for-the-badge&logo=githubpages&logoColor=00E5FF&labelColor=050505&color=00E5FF" height="48">
</a>

<br><br>

<img src="https://readme-svg-typing-generator.vercel.app/api?lines=alis&animation=glitch&color=00E5FF&size=52&duration=1400&pause=600&center=true&vCenter=true&width=380&height=78&repeat=true" alt="alis">

<img src="https://readme-svg-typing-generator.vercel.app/api?lines=LLM+Inference+%26+Optimization&animation=matrix&color=00FF9F&size=26&duration=4500&pause=4500&center=true&vCenter=true&width=760&height=55&repeat=true&font=monospace" alt="title">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=1800&pause=1400&color=FF5E00&center=true&vCenter=true&width=700&lines=Inference+Systems+Engineer;Serving+Architect;Blackwell+%26+Consumer+GPUs;Agentic+Workloads" alt="roles">

<br>

[![X](https://img.shields.io/badge/X-@import__alis-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/import_alis)
[![Portfolio](https://img.shields.io/badge/Journal-softmaxxer101.github.io-00E5FF?style=flat-square)](https://softmaxxer101.github.io/)
[![HF](https://img.shields.io/badge/HuggingFace-softmaxxer101-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/softmaxxer101)

</div>

---

### GPUs Used

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=2000&pause=1600&color=00E5FF&center=true&vCenter=true&width=720&lines=B300+%28single+node%2C+DeepSeek-V4-Flash-NVFP4%29;Dual+RTX+5090+%28Agentic+Serving+Lab%29;RTX+3050+6GB+%28Minikube+%2B+time-slicing%29;Vast.ai+rental+%28sub-%2420+runs%29" alt="gpus">

</div>

| GPU | Work | Notes |
|-----|------|-------|
| B300 | DeepSeek-V4-Flash-NVFP4 (168 GB) | Single-node concurrency & TTFT experiments |
| Dual RTX 5090 | Agentic Serving Lab | Qwen3.8-27B-NVFP4, full phase logging |
| RTX 3050 (6 GB) | KEDA Autoscaling Lab | Time-sliced into 3 virtual GPUs, Minikube + Dynamo |
| Vast.ai rentals | Larger models | Kept total cost under $20 |

---

### Recent Work

**DeepSeek-V4-Flash-NVFP4 on single B300** (with @yur_o_0)  
168 GB. Concurrency 1→32: 167 → 1,529 tok/s. TTFT 25 ms → 1.76 s. GVR and larger KV blocks were not free wins.  
[Blog](https://softmaxxer101.github.io/B300-DeepSeek-V4-Optimization/new-b300-deepseek-blog.pdf) · [Repo](https://github.com/softmaxxer101/B300-DeepSeek-V4-Optimization)

**KEDA Autoscaling Lab** — Minikube + SGLang + Dynamo on RTX 3050  
Time-sliced into 3 virtual GPUs. Elastic 1→3→1 scaling under burst load, live Grafana dashboards.  
[Blog](https://softmaxxer101.github.io/)

**Agentic Serving Lab** — dual 5090s, Qwen3.8-27B-NVFP4, <$20  
JSONL-logged phases, admission control, unexpected runs documented.  
[Reports](https://softmaxxer101.github.io/)

**NVIDIA Dynamo architecture**  
[PDF](https://softmaxxer101.github.io/dynamo-architecture/dynamo-architecture.pdf)

---

### Systems Built

<div align="center">

<img src="https://readme-svg-typing-generator.vercel.app/api?lines=Custom+vLLM+v1+engine+%28paged+KV+%2B+scheduler%29;Inference+gateway+%28SLA-aware+admission%29;KEDA+autoscaling+lab+%28Minikube+%2B+Dynamo%29;PagedAttention+%26+MLA+from+scratch;Sparse+attention+%2B+Lightning+Indexer&animation=typing&color=00E5FF&size=17&duration=2300&pause=1200&center=true&vCenter=true&width=820&height=48&repeat=true" alt="systems">

</div>

| System | Focus | Link |
|--------|-------|------|
| Custom Inference Engine | vLLM v1 internals, continuous batching | [qwenchana](https://github.com/softmaxxer101/qwenchana) |
| Inference Gateway | FastAPI queues, deadlines, Prometheus | [inference_gateway](https://github.com/softmaxxer101/inference_gateway) |
| Agentic Serving | Multi-phase harness, admission control | [agentic-serving](https://github.com/softmaxxer101/agentic-serving) |
| KEDA Autoscaling | Minikube, SGLang, Dynamo, time-slicing | [Portfolio](https://softmaxxer101.github.io/) |

---

### Skills & Tools

<div align="center">

[![Skills](https://skillicons.dev/icons?i=python,pytorch,docker,kubernetes,linux,prometheus,fastapi,grafana&perline=4&theme=dark)](https://skillicons.dev)

<br>

<img src="https://readme-svg-typing-generator.vercel.app/api?lines=vLLM+%7C+SGLang+%7C+TensorRT-LLM;PagedAttention+%7C+Continuous+Batching;DeepSeek+MLA+%7C+Sparse+Attention;KEDA+%7C+Helm+%7C+NVIDIA+Device+Plugin;AIPerf+%7C+NIXL+%7C+Grafana;NVFP4+%7C+Blackwell&animation=neon&color=FF5E00&size=16&duration=2100&pause=1100&center=true&vCenter=true&width=800&height=48&repeat=true" alt="stack">

</div>

---

### Metrics I Care About

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=2500&pause=1500&color=00FF9F&center=true&vCenter=true&width=700&lines=TTFT+%7C+TPOT+%7C+System+Throughput;Admission+Control+%7C+Queue+Depth;KV-Cache+Hit+Rate+%7C+Working+Set;Elastic+Scaling+%7C+GPU+Time-Slicing" alt="metrics">

</div>

---

<div align="center">

**Open to inference engineer / systems roles**

[Portfolio](https://softmaxxer101.github.io/) · [X](https://x.com/import_alis) · [GitHub](https://github.com/softmaxxer101)

</div>
