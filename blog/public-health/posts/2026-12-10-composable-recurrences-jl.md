---
title: "ComposableRecurrences.jl: A Julia Language for Discrete-Time Epidemic Models"
date: 2026-12-10
published:
tags:
  - public-health/disease-modeling
  - engineering/ai/for-science
type: article
source: https://samabbott.co.uk/posts/2026-12-08-composable-recurrences/
author:
  - Sam Abbott
summary_by: ai
draft: false
---
[ComposableRecurrences.jl: Composable and differentiable recurrences and convolutions in Julia.](https://samabbott.co.uk/posts/2026-12-08-composable-recurrences/)

This blog post announces version 0.2.0 of ComposableRecurrences.jl, a Julia package that provides an expression language for discrete-time infectious disease models. It covers renewal, convolution, depletion, mixing between strata and nowcasting operators, and aims to match the speed of hand-written custom adjoints across several AD backends and on GPUs. It also describes how the package was built largely by supervised LLM agents with testing and benchmarking guardrails, and walks through a multi-strata renewal model with CPU and GPU benchmarks.

