# GitSentry
## A Multi-Layered Shift-Left Approach to Reducing Secret Leakage in GitOps Pipelines

This repository will hold the write up for my Final Year Project for my Bsc (Hons) Computer Networks and Systems Management course from the Technological University of the Shannon.  
  
## Repositories
This project is split across two repositories:

- **[Hardened Application Repository](https://github.com/eb2033/GitSentry-Hardened-Application)**
- **[Baseline Application Repository](https://github.com/eb2033/GitSentry-Baseline-Application)**
  - Application source code, Dockerfile, and tests.

- **[Hardened Infrastructure Repository](https://github.com/eb2033/GitSentry-Hardened-IaC)**
- **[Baseline Infrastructure Repository](https://github.com/eb2033/GitSentry-Baseline-IaC)**
  - Terraform infrastructure, Kubernetes manifests, and GitOps configuration.

-  **[Test Compromised Action](https://github.com/eb2033/GitSentry-test-action)**
  - An example compromised action that aims to collect secrets that aren't detected at every job on the CI layers.
