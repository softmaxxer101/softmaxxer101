<div align="center">

<!-- Portfolio — big and first -->
<a href="https://softmaxxer101.github.io/">
  <img src="https://img.shields.io/badge/Portfolio-softmaxxer101.github.io-0a0a0a?style=for-the-badge&logo=github&logoColor=00E5FF&labelColor=000000&color=00E5FF" height="40" alt="Portfolio">
</a>

<br><br>

<!-- Main identity — heavy typing -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=42&duration=2800&pause=1200&color=00E5FF&center=true&vCenter=true&width=700&height=80&lines=alis;softmaxxer101" alt="alis">

<br>

<!-- Role cycle — heavier, slower -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=2200&pause=1800&color=FF5E00&center=true&vCenter=true&width=800&height=50&lines=Inference+Systems+Engineer;Serving+Architect;Paper→Code;Blackwell+Optimizer;Agentic+Workloads" alt="roles">

<br>

<!-- Subtle status line -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=2000&color=666666&center=true&vCenter=true&width=600&height=30&lines=building+systems+that+don’t+collapse+under+load;attention%2C+KV-cache%2C+admission+control%2C+real+hardware" alt="status">

<br><br>

[![X](https://img.shields.io/badge/X-@import__alis-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/import_alis)
[![GitHub](https://img.shields.io/badge/GitHub-softmaxxer101-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/softmaxxer101)

</div>

---

### Recent Horizon

**DeepSeek-V4-Flash-NVFP4 on a single B300** (with @yur_o_0)  
Higher concurrency massively raised throughput but destroyed TTFT. GVR and larger KV blocks were not free wins.

| Concurrency | Decode tok/s | TTFT     |
|-------------|--------------|----------|
| 1           | 167          | 25.7 ms  |
| 8           | 803          | 544 ms   |
| 32          | **1,529**    | 1.76 s   |

[Blog](https://softmaxxer101.github.io/B300-DeepSeek-V4-Optimization/new-b300-deepseek-blog.pdf) · [Repo](https://github.com/softmaxxer101/B300-DeepSeek-V4-Optimization)

**NVIDIA Dynamo distributed inference architecture**  
Technical paper + analysis.  
[PDF](https://softmaxxer101.github.io/dynamo-architecture/dynamo-architecture.pdf)

---

### Systems

| Project | Focus | Status |
|---------|-------|--------|
| **Agentic Serving Lab** | 3-phase harness: Qwen3-0.6B → Qwen3.8-27B-NVFP4 (dual 5090s) | Done |
| **Custom Inference Engine** | vLLM v1 internals from first principles (paged KV, continuous batching, scheduler) | Done |
| **Inference Gateway** | FastAPI + vLLM: queues, deadlines, SLAs, Prometheus + JSONL | Done |
| **PagedAttention from scratch** | Pure PyTorch block tables + online softmax | Done |

All write-ups live on the [portfolio](https://softmaxxer101.github.io/).

---

### Stack (cycling)

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2500&pause=1500&color=00E5FF&center=true&vCenter=true&width=700&lines=vLLM%20%7C%20SGLang%20%7C%20TensorRT-LLM;PagedAttention%20%7C%20Continuous+Batching%20%7C%20KV-aware;FastAPI%20%7C%20Prometheus%20%7C%20JSONL+observability;NVFP4%20%7C%20Blackwell%20%7C%20Disaggregated+serving" alt="stack">

</div>

---

<div align="center">

**Open to inference engineer / systems roles**  
[Portfolio](https://softmaxxer101.github.io/) · [X](https://x.com/import_alis)

</div>
