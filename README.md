# infermark

Benchmark any OpenAI-compatible LLM endpoint from the command line.

infermark measures throughput, requests per second, total latency, time to first
token (TTFT), inter-token latency (ITL), and error rates at several concurrency
levels.

## Install

```bash
pip install infermark[cli]
```

## Quick start

```bash
infermark run http://localhost:8000/v1 \
  --model llama-3 \
  --concurrency 1,4,8,16 \
  --requests 50
```

Save results as JSON or Markdown:

```bash
infermark run http://localhost:8000/v1 --output report.json
infermark run http://localhost:8000/v1 --markdown report.md
```

Pass provider-specific request options when needed:

```bash
infermark run http://localhost:8000/v1 \
  --extra-body '{"temperature": 0, "top_p": 0.9}'
```

## Python API

```python
from infermark import BenchmarkConfig, run_benchmark

report = run_benchmark(BenchmarkConfig(
    url="http://localhost:8000/v1",
    model="llama-3",
    concurrency_levels=[1, 4, 8],
    n_requests=50,
))

print(report.best_throughput().tokens_per_second)
```

The endpoint must support the OpenAI chat completions API, including services
such as vLLM, TGI, Ollama, SGLang, and llama.cpp.
