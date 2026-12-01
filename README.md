# Kubernetes, Cloud & Infrastructure Labs

A consolidated repository of cloud computing, virtualization, container orchestration, and Infrastructure-as-Code (IaC) labs—covering hypervisor benchmarking, Docker microservices, Kubernetes scheduling policies, and Terraform provisioning.

## Modules

| # | Directory | Focus | Key Highlights |
|---|---|---|---|
| 01 | [`01-hypervisor-benchmark-proxmox-vs-vmware`](./01-hypervisor-benchmark-proxmox-vs-vmware) | Type-1 vs. Type-2 Hypervisor CPU Study | Empirical CPU performance comparison between bare-metal Proxmox VE (KVM) and hosted VMware Workstation on identical Ubuntu VMs. |
| 02 | [`02-hypervisor-throughput-latency`](./02-hypervisor-throughput-latency) | Virtualization Throughput & Latency | Follow-up evaluation of computational throughput and scheduling latency across Type-1 and Type-2 hypervisors. |
| 03 | [`03-docker-microservices-loadtest`](./03-docker-microservices-loadtest) | Containerized Microservices Load Testing | 3 containerized REST microservices on a user-defined Docker bridge network load-tested at 1–16 concurrent workloads. |
| 04 | [`04-k8s-flask-microservices`](./04-k8s-flask-microservices) | Two-Tier Kubernetes Microservices | Containerized Python Flask frontend + catalog API deployed on a 3-node Kind cluster with DNS service discovery, replica scaling, and resource limits. |
| 05 | [`05-k8s-edge-vs-cloud-scheduling`](./05-k8s-edge-vs-cloud-scheduling) | Edge vs. Cloud Pod Placement | 3-node Kind cluster using `node-type=edge` / `node-type=cloud` labels and `nodeSelector` to enforce scheduling and cross-node Service discovery. |
| 06 | [`06-k8s-priority-pod-preemption`](./06-k8s-priority-pod-preemption) | Kubernetes PriorityClass & Preemption | Demonstrates `kube-scheduler` pod prioritization and preemption behavior under cluster resource contention. |
| 07 | [`07-terraform-docker-iac`](./07-terraform-docker-iac) | Terraform Infrastructure as Code | Provisioning and managing multiple independent Docker containers (Nginx & Python HTTP) using Terraform and the `kreuzwerker/docker` provider. |

## Core Technologies
`Kubernetes (Kind)` · `Docker` · `Terraform (HCL)` · `Python (Flask)` · `Proxmox VE` · `Linux`
