# Reproducible Evaluation Framework for Japanese LLMs

This repository provides a reproducible verification framework for evaluating
Japanese Large Language Models (LLMs), focusing on evaluation stability and
environment-dependent variability rather than peak performance.

## Motivation
Evaluation results of Japanese LLMs often vary across hardware, runtime,
and implementation environments. This project aims to make such variability
explicit, measurable, and comparable.

## Scope
- Design and implementation of a reproducible evaluation runner
- Unified JSON-based result logging
- Separation of fragile factors in Japanese LLM evaluation
- NOT focused on leaderboard-style performance comparison

## Status
Under active development.
Initial runner implementation and smoke tests are in progress.

## Related Publication
"Design of a Reproducible Verification Framework for Evaluating Japanese Language Models"
(IEICE General Conference, 2026)

## License
MIT
