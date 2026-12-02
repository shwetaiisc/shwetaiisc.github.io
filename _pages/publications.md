---
layout: page
permalink: /publications/
title: publications
description: Publications in reverse chronological order. (*) denotes equal contribution.
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

## papers in preparation

- **Rocky: End-to-End GPU Acceleration for RocksDB on SSDs**<br>
  <u>Shweta Pandey</u>, Arkaprava Basu<br>
  A GPU-accelerated RocksDB for workloads whose data resides on SSDs. Rocky moves both foreground requests and background storage operations to the GPU, caches frequently accessed data in GPU memory, and uses direct GPU–SSD I/O for storage operations. It delivers 14.9× higher throughput and 11.2× higher throughput per dollar than CPU RocksDB.

- **PrismLLM: Request Segmentation for Efficient Multi-GPU LLM Serving**<br>
  <u>Shweta Pandey</u>\*, Ashwin Kurella\*, et al.<br>
  An intra-datacenter request-routing system for LLM serving under strict latency SLOs. PrismLLM routes requests across GPU serving replicas based on prefill length, separating heterogeneous requests and reducing interference between short- and long-prefill workloads to improve tail latency and serving throughput.

## published

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
