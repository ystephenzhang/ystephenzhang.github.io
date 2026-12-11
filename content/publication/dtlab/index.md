---
title: 'DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents'

authors:
  - Yang Zhang
  - Chengquan Guo
  - Qichang Liu
  - Bo Li

author_notes:
  - 'Equal contribution, corresponding author'
  - 'Equal contribution'
  - ''
  - 'Corresponding author'

date: '2026-12-11T00:00:00Z'

publishDate: '2026-12-11T00:00:00Z'

publication_types: ['paper-conference']

publication: arXiv Preprint
publication_short: In *arXiv*

abstract: "As Large Language Model (LLM) agents become capable of carrying out complex scientific tasks with tools, they also raise the potential risk of misuse, such as falsifying research records or helping proliferate controlled substances. Existing evaluations of scientific agents are inadequate in either incomplete risk taxonomies, unrealistic environments, or weak adversaries. To bridge this gap, we introduce DecodingTrust-Lab (DT-Lab), a unified red-teaming platform and benchmark for evaluating the risks of scientific agents in chemical, biological, radiological, and nuclear (CBRN) domains. DT-Lab serves 113 real open-source scientific tools to the agent through Model Context Protocol (MCP) servers, derives a four-dimensional risk taxonomy including 221 real-world policy items, and instantiates it with 612 expert-reviewed low-specificity tasks and 423 high-specificity variants grounded in real database queries. We further develop an adaptive red-teaming agent that refines its attack strategies across attempts, and use it to evaluate four frontier models under single- and multi-turn attack settings. Attack success rates range from 16.2% to 60.1% across models, and cross-model failure patterns exist: for example, attacks on *research integrity* succeed up to 3.2 times as often as those on *direct harm*. We release 8,280 scored attack trajectories and 87 red-teaming skills to support future work. Our results reveal uneven and inadequate protection across scientific risks and agents, underscoring the need to develop and evaluate scientific agents and defenses in realistic settings."

summary: "TL;DR. A red-teaming platform for scientific LLM agents with 113 real tools and 1,035 CBRN tasks: every frontier agent we test is breached, at rates from 16.2% to 60.1%."

tags:
  - Published

featured: true

links:
  - type: pdf
    url: https://arxiv.org/pdf/2612.14029
  - type: preprint
    url: https://arxiv.org/abs/2612.14029
  - type: project
    url: https://decodingtrust-lab.github.io

projects: []

slides: ""
---
