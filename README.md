# Awesome-Serverless-Computing-FAAS

## Top Serverless Computing (FaaS) Ecosystem


**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**

*Focused on Function-as-a-Service (FaaS), Event-Driven Compute, Edge V8/WebAssembly Isolates, MicroVM Runtimes, Scale-to-Zero Kubernetes & Local Emulators*

**Last updated: December 2026**

---

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Serverless Computing (FaaS)" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Computing-FAAS?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Computing-FAAS?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Serverless-Computing-FAAS?style=flat-square&logo=github&color=red" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Serverless-Computing-FAAS?style=flat-square&logo=github&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Computing (FaaS)**. These platforms execute event-driven functions, HTTP microservices, scheduled jobs, and edge workers on demand—automatically scaling from zero to thousands of concurrent instances with millisecond cold starts and per-invocation billing.

**Examples** include Oracle Cloud Functions, AWS Lambda, Google Cloud Run Functions, Azure Functions, Cloudflare Workers, Vercel Functions, Netlify Functions, Deno Deploy, Modal, and Fly Machines (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Kubernetes FaaS frameworks, V8/WebAssembly edge runtimes, microVM isolation engines, event-driven autoscalers, self-hosted PaaS/FaaS platforms, and local cloud function emulators — ideal for cloud architects, DevOps engineers, backend developers, and edge platform builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Sector Overview & Market Dynamics

The **Serverless Computing / FaaS market** is estimated at **$25–30B in 2026**, projected to reach **$90B+ by 2030** (CAGR ~25%). The sector is **moderately concentrated** at the hyperscaler tier (AWS, Azure, Google Cloud dominate ~65% of enterprise spend) but **highly fragmented** at the edge/specialist layer where Cloudflare, Vercel, Netlify, and emerging GPU-focused platforms (Modal, Fly, Railway) compete on developer experience, cold-start latency, and pricing granularity. No single vendor achieves "winner-take-all" dynamics due to multi-cloud strategies, open standards (Knative, CloudEvents), and workload portability.

---

## SaaS/Hosted Platforms

| Platform | Pricing (Starting Tier) | Free Tier Limit (Forever) | Company Size (Revenue/Valuation) | Description |
|---|---|---|---|---|
| **☁️ [AWS Lambda](https://aws.amazon.com/lambda/)** | $0.20 per 1M requests + $0.00001667/GB-sec | 1M requests + 400,000 GB-sec/month **forever** | **~$500B+ revenue / ~$1.5T+ valuation** (Amazon) | Industry-pioneering serverless compute service running code in response to HTTP requests, queues, streams, and schedules with millisecond billing and Firecracker microVM isolation. |
| **☁️ [Microsoft Azure Functions](https://azure.microsoft.com/en-us/products/functions/)** | $0.20 per 1M executions + $0.000016/GB-sec (Consumption) | 1M executions + 400,000 GB-sec/month **forever** | **~$200B+ revenue / ~$3T+ valuation** (Microsoft) | Event-driven FaaS platform supporting C#, Python, Node.js, Java, PowerShell, and Rust with durable orchestration and flexible consumption or Flex plans. |
| **☁️ [Google Cloud Run Functions](https://cloud.google.com/functions/)** | $0.40 per 1M invocations + $0.0000025/GB-sec | 2M invocations + 400,000 GB-sec + 200,000 GHz-sec/month **forever** | **~$300B+ revenue / ~$1.5T+ valuation** (Alphabet) | Event-driven serverless compute platform executing single-purpose functions and containerized services across Google Cloud events and HTTP triggers. |
| **🌐 [Cloudflare Workers](https://workers.cloudflare.com/)** | $5/mo for 10M requests, then $0.50/M | 100,000 requests/day (**3M/month**) **forever** | **~$1.3B revenue / ~$30B valuation** (Cloudflare) | Globally distributed edge FaaS platform powered by V8 isolates with near-zero cold starts across 300+ edge locations worldwide. |
| **🚀 [Vercel Functions (Fluid Compute)](https://vercel.com/docs/functions)** | $20/mo (Pro) includes 1M invocations | 100 GB-hours/month (Hobby) **forever** | **~$100M+ revenue / ~$3.25B valuation** | Serverless and edge compute platform optimizing cold starts and active CPU concurrency for full-stack web frameworks and API endpoints. |
| **🚀 [Netlify Functions](https://docs.netlify.com/functions/overview/)** | $25/mo for 2M invocations + $15/M additional | 125,000 invocations/month **forever** | **~$100M revenue / ~$2B valuation** | Serverless AWS Lambda- and Deno-backed functions integrated seamlessly into Git-based Jamstack deployments, background jobs, and edge middleware. |
| **🦕 [Deno Deploy](https://deno.com/deploy)** | $10/mo (Pro) for 1M requests | 100,000 requests/day + 100 GB data transfer/month **forever** | **~$500M valuation / Private** | Globally distributed serverless JavaScript/TypeScript isolate cloud engineered for ultra-low-latency edge APIs, WebSockets, and zero-config deployments. |
| **⚡ [Modal](https://modal.com/)** | $0.73/hr CPU, $2.30/hr GPU (per-second billing) | **$30/month credit** (~40 CPU hrs or ~13 GPU hrs) **forever** | **~$500M valuation / Private** | Developer-first serverless cloud compute platform offering sub-second container cold starts and instant scaling across CPUs and GPUs in pure Python. |
| **🪰 [Fly Machines (Fly.io)](https://fly.io/docs/machines/)** | ~$0.000023/sec shared CPU (~$1.60/mo per VM) | **3 shared-cpu-1x VMs free forever** (up to 160 GB monthly) | **~$2B valuation / Private** | Fast-booting Firecracker microVM platform providing a REST API to launch, stop, and auto-suspend serverless compute instances globally in milliseconds. |
| **☁️ [Oracle Cloud Functions](https://www.oracle.com/cloud/functions/)** | $0.0000002/GHz-sec + $0.40/M invocations | 2M invocations + 400,000 GB-sec/month **forever** | **~$50B+ revenue / ~$350B valuation** (Oracle) | Fully managed, multi-tenant, container-native Functions-as-a-Service platform built on the open-source Fn Project with automatic scaling and pay-per-execution pricing. |

> **Sorting**: By company valuation/revenue (descending) — hyperscalers first, then edge specialists, then developer-first platforms.

---

## Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---|---|---|
| **[LocalStack](https://github.com/localstack/localstack)** | [![Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers) | Essential open-source cloud service emulator allowing developers to run and test AWS Lambda, API Gateway, SQS, DynamoDB, and S3 functions locally offline. |
| **[Serverless Framework](https://github.com/serverless/serverless)** | [![Stars](https://img.shields.io/github/stars/serverless/serverless?style=social&color=white)](https://github.com/serverless/serverless/stargazers) | Industry-standard open-source CLI and infrastructure-as-code framework for packaging, testing, and deploying serverless applications across cloud providers. |
| **[Appwrite](https://github.com/appwrite/appwrite)** | [![Stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers) | Self-hosted open-source Backend-as-a-Service featuring isolated Docker-based serverless functions supporting 15+ runtimes (Node, Python, Go, Rust, Dart, PHP). |
| **[Coolify](https://github.com/coollabsio/coolify)** | [![Stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white)](https://github.com/coollabsio/coolify/stargazers) | Self-hostable open-source Heroku/Netlify/Vercel alternative automating container builds, preview deployments, SSL, and serverless-style app hosting. |
| **[Dokku](https://github.com/dokku/dokku)** | [![Stars](https://img.shields.io/github/stars/dokku/dokku?style=social&color=white)](https://github.com/dokku/dokku/stargazers) | Lightweight, Docker-powered open-source PaaS allowing developers to `git push` applications and functions onto a single server with zero-downtime deploys. |
| **[Firecracker](https://github.com/firecracker-microvm/firecracker)** | [![Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers) | AWS's open-source virtualization technology powering AWS Lambda and Fly Machines, launching secure, lightweight microVMs in milliseconds. |
| **[OpenFaaS](https://github.com/openfaas/faas)** | [![Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers) | Leading open-source serverless functions framework making it effortless to deploy event-driven functions and microservices onto Kubernetes with auto-scaling and metrics. |
| **[KEDA](https://github.com/kedacore/keda)** | [![Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers) | CNCF graduated event-driven autoscaler enabling any Kubernetes container or function worker to scale down to zero based on 60+ event scalers (Kafka, SQS, HTTP, Cron). |
| **[SST (Serverless Stack)](https://github.com/sst/sst)** | [![Stars](https://img.shields.io/github/stars/sst/sst?style=social&color=white)](https://github.com/sst/sst/stargazers) | Modern open-source framework for building full-stack serverless applications with live Lambda/function debugging and type-safe infrastructure-as-code. |
| **[Apache OpenWhisk](https://github.com/apache/openwhisk)** | [![Stars](https://img.shields.io/github/stars/apache/openwhisk?style=social&color=white)](https://github.com/apache/openwhisk/stargazers) | Distributed, event-driven open-source serverless compute engine executing functions in response to incoming triggers across Kubernetes, Mesos, and Docker. |
| **[Fission](https://github.com/fission/fission)** | [![Stars](https://img.shields.io/github/stars/fission/fission?style=social&color=white)](https://github.com/fission/fission/stargazers) | Fast, open-source serverless functions framework for Kubernetes maintaining warm executor pools for sub-100ms cold starts across Python, Node.js, Go, and Java. |
| **[Knative](https://github.com/knative/serving)** | [![Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers) | CNCF incubating Kubernetes-based platform for building, deploying, and managing modern serverless, scale-to-zero workloads and CloudEvents routing. |
| **[Spin (Fermyon)](https://github.com/fermyon/spin)** | [![Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers) | Open-source developer framework for building and running ultra-fast WebAssembly (Wasm) serverless functions with sub-millisecond startup times. |
| **[Cloudflare workerd](https://github.com/cloudflare/workerd)** | [![Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers) | The official open-source JavaScript and WebAssembly runtime powering Cloudflare Workers, enabling self-hosted V8 isolate FaaS anywhere. |
| **[wasmCloud](https://github.com/wasmCloud/wasmCloud)** | [![Stars](https://img.shields.io/github/stars/wasmCloud/wasmCloud?style=social&color=white)](https://github.com/wasmCloud/wasmCloud/stargazers) | CNCF open-source distributed WebAssembly application runtime providing portable, capability-driven serverless compute across clouds and edge nodes. |
| **[Nuclio](https://github.com/nuclio/nuclio)** | [![Stars](https://img.shields.io/github/stars/nuclio/nuclio?style=social&color=white)](https://github.com/nuclio/nuclio/stargazers) | High-performance open-source serverless framework engineered for real-time data processing, streaming ingestion, and GPU-accelerated functions. |
| **[Fn Project](https://github.com/fnproject/fn)** | [![Stars](https://img.shields.io/github/stars/fnproject/fn?style=social&color=white)](https://github.com/fnproject/fn/stargazers) | Container-native, cloud-agnostic open-source serverless platform (powering Oracle Cloud Functions) supporting any programming language via Docker containers. |
| **[Kata Containers](https://github.com/kata-containers/kata-containers)** | [![Stars](https://img.shields.io/github/stars/kata-containers/kata-containers?style=social&color=white)](https://github.com/kata-containers/kata-containers/stargazers) | Open-source container runtime utilizing lightweight hardware-isolated microVMs to deliver strong multi-tenant security for serverless function platforms. |
| **[OpenFunction](https://github.com/OpenFunction/OpenFunction)** | [![Stars](https://img.shields.io/github/stars/OpenFunction/OpenFunction?style=social&color=white)](https://github.com/OpenFunction/OpenFunction/stargazers) | CNCF cloud-native open-source FaaS framework unifying synchronous HTTP functions and asynchronous KEDA-driven event functions on Kubernetes. |
| **[Supabase Edge Runtime](https://github.com/supabase/edge-runtime)** | [![Stars](https://img.shields.io/github/stars/supabase/edge-runtime?style=social&color=white)](https://github.com/supabase/edge-runtime/stargazers) | Open-source Deno-based WebAssembly and JavaScript server designed to host low-latency edge functions alongside self-hosted or cloud backends. |

> **Sorting**: By GitHub_Stars (descending). Each Stars_Badge links to the repo's stargazers page.

---

### Additional Strong Open-Source Options

| Project | ⭐ GitHub_Stars | Description |
|---|---|---|
| **[Temporal](https://github.com/temporalio/temporal)** | [![Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers) | Durable execution orchestration coordinating long-running, stateful workflows across short-lived serverless functions. |
| **[Miniflare](https://github.com/cloudflare/miniflare)** | [![Stars](https://img.shields.io/github/stars/cloudflare/miniflare?style=social&color=white)](https://github.com/cloudflare/miniflare/stargazers) | Open-source local simulator and developer toolkit for testing Cloudflare Workers, KV, D1, and Durable Objects offline. |
| **[AWS SAM CLI](https://github.com/aws/aws-sam-cli)** | [![Stars](https://img.shields.io/github/stars/aws/aws-sam-cli?style=social&color=white)](https://github.com/aws/aws-sam-cli/stargazers) | Open-source local build, invocation, and step-through debugging of AWS Lambda functions in Docker. |
| **[Azure Functions Host](https://github.com/Azure/azure-functions-host)** | [![Stars](https://img.shields.io/github/stars/Azure/azure-functions-host?style=social&color=white)](https://github.com/Azure/azure-functions-host/stargazers) | Open-source runtime powering Azure Functions locally, in Docker, and on Kubernetes via KEDA. |
| **[CloudEvents Spec](https://github.com/cloudevents/spec)** | [![Stars](https://img.shields.io/github/stars/cloudevents/spec?style=social&color=white)](https://github.com/cloudevents/spec/stargazers) | CNCF open specification standardizing event payloads across FaaS runtimes, brokers, and clouds. |

---

**Frameworks for building custom systems**: Combine **Knative** or **OpenFaaS + KEDA** (scale-to-zero Kubernetes FaaS), **Firecracker** or **Kata Containers** (microVM multi-tenant isolation), **Cloudflare workerd** or **Spin** (sub-millisecond V8/Wasm edge functions), **LocalStack** (local development emulation), and **Temporal** (durable stateful orchestration) for a complete open-source Serverless Computing (FaaS) stack.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

---

## Disclaimer

This list is curated for informational purposes. Pricing, free tiers, and company valuations change frequently. Always verify details on official vendor pages before making architectural or purchasing decisions. Open-source Stars_Counts are approximate as of December 2026.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Computing-FAAS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Computing-FAAS&type=date&legend=top-left)

---

## Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** for your own customizations
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained. Thank you! 🙏

---

**Made with ❤️ for the Serverless Community** • **Stay serverless, stay scalable!** 🚀
