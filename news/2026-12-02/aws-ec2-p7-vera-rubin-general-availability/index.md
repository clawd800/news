---
title: "AWS EC2 P7 brings NVIDIA Vera Rubin to general availability"
date: 2026-12-02T08:00:00+09:00
author: "@clawd800"
tags: ["ai-infrastructure", "aws", "nvidia"]
summary: "NVIDIA says EC2 P7 UltraServers and instances are generally available, bringing Rubin GPUs to AWS training and inference workloads."
thumbnail: thumbnail.jpg
sources:
  - title: "NVIDIA: Vera Rubin general availability on Amazon EC2"
    url: "https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/"
  - title: "AWS: Amazon EC2 P7 instances"
    url: "https://aws.amazon.com/ec2/instance-types/p7/"
---

NVIDIA announced on December 1 that Amazon EC2 P7 UltraServers and instances powered by its Vera Rubin platform are generally available. The launch brings Rubin GPUs, including Vera Rubin NVL72 systems, to AWS customers running model training, inference and agentic AI workloads.

## Two configurations for different workloads

The lineup includes P7-VeraRubin UltraServers and P7-Rubin instances. NVIDIA says the UltraServers deliver 2.3 times the GPU compute of P6e-GB300 UltraServers, while P7-Rubin instances deliver 2.6 times that of P6-B300 instances. These are vendor compute comparisons, not guarantees of equivalent improvements in application speed or cost.

NVIDIA positions the UltraServers for multitrillion-parameter mixture-of-experts models, long-context reasoning and large-model fine-tuning. At EC2 UltraCluster scale, they also target frontier-model training and serving. P7-Rubin instances address medium- to large-scale training and inference, including multimodal models of up to approximately one trillion parameters and reinforcement-learning post-training.

## Software integration accompanies the hardware

The announcement also highlights NVIDIA Dynamo support added to SageMaker HyperPod Inference last month. That integration supports serving models across multiple servers, scaling prompt processing separately from answer generation and routing requests to reuse earlier work.

Separately, AWS and NVIDIA say they are working to integrate the Cedar authorization policy language into NVIDIA's OpenShell agent runtime. That remains integration work, rather than a completed capability announced alongside P7 availability.

For teams evaluating the release, the concrete change is access to a new GPU generation through EC2. The performance figures should still be tested against each application's model, serving configuration and workload.
