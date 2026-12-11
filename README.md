# Awesome-Serverless-Computing-FAAS

# Top Serverless Computing (FaaS) Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Function-as-a-Service (FaaS), Event-Driven Compute, Edge V8/WebAssembly Isolates, MicroVM Runtimes, Scale-to-Zero Kubernetes & Local Emulators*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Computing (FaaS)**. These platforms execute event-driven functions, HTTP microservices, scheduled jobs, and edge workers on demand—automatically scaling from zero to thousands of concurrent instances with millisecond cold starts and per-invocation billing.

**Examples** include Oracle Cloud Functions, AWS Lambda, Google Cloud Run Functions, Azure Functions, Cloudflare Workers, Vercel Functions, Netlify Functions, Deno Deploy, Modal, and Fly Machines (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Kubernetes FaaS frameworks, V8/WebAssembly edge runtimes, microVM isolation engines, event-driven autoscalers, self-hosted PaaS/FaaS platforms, and local cloud function emulators — ideal for cloud architects, DevOps engineers, backend developers, and edge platform builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Functions](https://oracle.com)**  
  Fully managed, multi-tenant, container-native Functions-as-a-Service platform built on the open-source Fn Project with automatic scaling and pay-per-execution pricing.

- **[AWS Lambda](https://amazon.com)**  
  Industry-pioneering serverless compute service running code in response to HTTP requests, queues, streams, and schedules with millisecond billing and Firecracker microVM isolation.

- **[Google Cloud Run Functions (formerly Cloud Functions)](https://google.com)**  
  Event-driven serverless compute platform executing single-purpose functions and containerized services across Google Cloud events and HTTP triggers.

- **[Azure Functions](https://microsoft.com)**  
  Event-driven FaaS platform supporting C#, Python, Node.js, Java, PowerShell, and Rust with durable orchestration and flexible consumption or Flex plans.

- **[Cloudflare Workers](https://cloudflare.com)**  
  Globally distributed edge FaaS platform powered by V8 isolates with near-zero cold starts across 300+ edge locations worldwide.

- **[Vercel Functions (Fluid Compute)](https://vercel.com)**  
  Serverless and edge compute platform optimizing cold starts and active CPU concurrency for full-stack web frameworks and API endpoints.

- **[Netlify Functions](https://netlify.com)**  
  Serverless AWS Lambda- and Deno-backed functions integrated seamlessly into Git-based Jamstack deployments, background jobs, and edge middleware.

- **[Deno Deploy](https://deno.com)**  
  Globally distributed serverless JavaScript/TypeScript isolate cloud engineered for ultra-low-latency edge APIs, WebSockets, and zero-config deployments.

- **[Modal](https://modal.com)**  
  Developer-first serverless cloud compute platform offering sub-second container cold starts and instant scaling across CPUs and GPUs in pure Python.

- **[Fly Machines (Fly.io)](https://fly.io)**  
  Fast-booting Firecracker microVM platform providing a REST API to launch, stop, and auto-suspend serverless compute instances globally in milliseconds.

## Open-Source GitHub Projects

- **[OpenFaaS](https://github.com)**  
  Leading open-source serverless functions framework making it effortless to deploy event-driven functions and microservices onto Kubernetes with auto-scaling and metrics.

- **[Knative (Serving & Eventing)](https://github.com)**  
  CNCF incubating Kubernetes-based platform for building, deploying, and managing modern serverless, scale-to-zero workloads and CloudEvents routing.

- **[Fn Project](https://github.com)**  
  Container-native, cloud-agnostic open-source serverless platform (powering Oracle Cloud Functions) supporting any programming language via Docker containers.

- **[Apache OpenWhisk](https://github.com)**  
  Distributed, event-driven open-source serverless compute engine executing functions in response to incoming triggers across Kubernetes, Mesos, and Docker.

- **[Fission](https://github.com)**  
  Fast, open-source serverless functions framework for Kubernetes maintaining warm executor pools for sub-100ms cold starts across Python, Node.js, Go, and Java.

- **[Kubeless / Nuclio](https://github.com)**  
  High-performance open-source serverless framework engineered for real-time data processing, streaming ingestion, and GPU-accelerated functions.

- **[OpenFunction](https://github.com)**  
  CNCF cloud-native open-source FaaS framework unifying synchronous HTTP functions and asynchronous KEDA-driven event functions on Kubernetes.

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)**  
  CNCF graduated event-driven autoscaler enabling any Kubernetes container or function worker to scale down to zero based on 60+ event scalers (Kafka, SQS, HTTP, Cron).

- **[Cloudflare workerd](https://github.com)**  
  The official open-source JavaScript and WebAssembly runtime powering Cloudflare Workers, enabling self-hosted V8 isolate FaaS anywhere.

- **[Supabase Edge Runtime](https://github.com)**  
  Open-source Deno-based WebAssembly and JavaScript server designed to host low-latency edge functions alongside self-hosted or cloud backends.

- **[Spin (Fermyon)](https://github.com)**  
  Open-source developer framework for building and running ultra-fast WebAssembly (Wasm) serverless functions with sub-millisecond startup times.

- **[wasmCloud](https://github.com)**  
  CNCF open-source distributed WebAssembly application runtime providing portable, capability-driven serverless compute across clouds and edge nodes.

- **[Firecracker](https://github.com)**  
  AWS's open-source virtualization technology powering AWS Lambda and Fly Machines, launching secure, lightweight microVMs in milliseconds.

- **[Kata Containers](https://github.com)**  
  Open-source container runtime utilizing lightweight hardware-isolated microVMs to deliver strong multi-tenant security for serverless function platforms.

- **[Appwrite (Open-Source Functions Runtime)](https://github.com)**  
  Self-hosted open-source Backend-as-a-Service featuring isolated Docker-based serverless functions supporting 15+ runtimes (Node, Python, Go, Rust, Dart, PHP).

- **[Coolify](https://github.com)**  
  Self-hostable open-source Heroku/Netlify/Vercel alternative automating container builds, preview deployments, SSL, and serverless-style app hosting.

- **[Dokku](https://github.com)**  
  Lightweight, Docker-powered open-source PaaS allowing developers to `git push` applications and functions onto a single server with zero-downtime deploys.

- **[Serverless Framework (`serverless/serverless`)](https://github.com)**  
  Industry-standard open-source CLI and infrastructure-as-code framework for packaging, testing, and deploying serverless applications across cloud providers.

- **[SST (Serverless Stack)](https://github.com)**  
  Modern open-source framework for building full-stack serverless applications with live Lambda/function debugging and type-safe infrastructure-as-code.

- **[LocalStack](https://github.com)**  
  Essential open-source cloud service emulator allowing developers to run and test AWS Lambda, API Gateway, SQS, DynamoDB, and S3 functions locally offline.

### Additional Strong Open-Source Options

- **[Azure Functions Host (`Azure/azure-functions-host`)](https://github.com)** for the open-source runtime powering Azure Functions locally, in Docker, and on Kubernetes via KEDA.
- **[Miniflare](https://github.com)** for the open-source local simulator and developer toolkit for testing Cloudflare Workers, KV, D1, and Durable Objects offline.
- **[AWS SAM CLI (`aws/aws-sam-cli`)](https://github.com)** for open-source local build, invocation, and step-through debugging of AWS Lambda functions in Docker.
- **[Temporal](https://github.com)** for durable execution orchestration coordinating long-running, stateful workflows across short-lived serverless functions.
- **[CloudEvents (`cloudevents/spec`)](https://github.com)** for the CNCF open specification standardizing event payloads across FaaS runtimes, brokers, and clouds.

**Frameworks for building custom systems**: Combine **Knative** or **OpenFaaS + KEDA** (scale-to-zero Kubernetes FaaS), **Firecracker** or **Kata Containers** (microVM multi-tenant isolation), **Cloudflare workerd** or **Spin** (sub-millisecond V8/Wasm edge functions), **LocalStack** (local development emulation), and **Temporal** (durable stateful orchestration) for a complete open-source Serverless Computing (FaaS) stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.
