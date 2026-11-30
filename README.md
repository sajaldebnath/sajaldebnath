# Sajal Debnath

**Staff Architect — Cloud Services, Broadcom (VMware) · 23+ years in infrastructure**

I design private cloud and platform architecture — VMware Cloud Foundation,
Kubernetes, and now the AI infrastructure that runs on top of them.
VCDX-Architect #296 · VCF–VKS certified · Author of *Mastering PowerCLI* (Packt) · 2 granted US patents ·
vExpert 2016–2026 · CTO Ambassador 2018–2023

📝 Writing: [sajaldebnath.com](https://sajaldebnath.com) — deep, tested posts,
not summaries. Current series: **Kubernetes Internals for VMware Architects**.

## Current focus (2027)

- **Kubernetes internals.** My day job covers VKS (VCF–VKS certified), TKGI
  and OpenShift-as-a-Service. I am now working on a series on upstream
  Kubernetes internals — kubeadm, etcd, the scheduler, kubelet, and how
  clusters break and get fixed — and working towards the CKA, target
  Feb 27, 2027.
- **AI infrastructure.** Building on VMware Private AI work and AI/ML
  programmes at IISc and BITS Pilani: training and evaluating models, and
  serving them on Kubernetes with vLLM, measured on latency and cost per token.
- **Tools.** I write tools when I hit a problem that existing tools do not
  solve well. Currently building a bidirectional Kubernetes portability
  checker: it scans a cluster and its manifests on VKS, EKS, AKS, GKE or
  OpenShift, finds the platform-specific dependencies — storage classes,
  ingress annotations, identity and add-on assumptions — and reports what
  needs to change to move the workloads to any of the other platforms,
  in either direction, with the replacement for each finding.
  Terraform is learned the same way: a landing zone built and published
  as code, not as a course exercise.

## Start here

- [`bits_pilani_capstone_project`](https://github.com/sajaldebnath/bits_pilani_capstone_project) — FastAPI + scikit-learn retail forecasting, structured app with tests (pytest). My most production-shaped Python work.
- [`vm-to-containers-3-tier-app`](https://github.com/sajaldebnath/vm-to-containers-3-tier-app) — VM app → Docker Compose → Kubernetes manifests → Helm, with a linked blog series.
- [`demo-3-tier-app`](https://github.com/sajaldebnath/demo-3-tier-app) — ready-to-use demo 3-tier app for lab environments.
- [`topic_sentiment_analysis`](https://github.com/sajaldebnath/topic_sentiment_analysis) — IISc sentiment-analysis capstone.

## Earlier work

A decade of VMware automation — PowerCLI scripts, vSphere security hardening,
vROps Python tooling, vRA auto-scaling, TKGI monitoring, OpenShift-as-a-Service.
It is the history behind the book and the VCDX; the repos above are where the
current work lives.
