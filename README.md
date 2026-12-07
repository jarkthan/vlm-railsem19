# vlm-railsem19

Physical AI in Simulation: Vision-Language-Action Policies for Autonomous Train Driving

This project explores the application of Physical AI to autonomous train operations using simulation environments. The focus is on developing and evaluating Vision-Language-Action (VLA) policies and world-model-based approaches that enable trains to perceive their surroundings, interpret operational instructions, and execute safe driving actions.

Unlike traditional rule-based train automation systems, VLA models combine perception, reasoning, and control within a unified AI architecture. By leveraging large-scale simulation, these models can be trained and tested across diverse railway scenarios before deployment in real-world environments.

This project aligns with the growing interest in next-generation railway automation, intelligent transportation systems, and AI-driven mobility solutions.

### Railway systems face increasing demands for:
- Improved operational efficiency
- Enhanced safety and reliability
- Reduced operational costs
- Greater network capacity
- Increased automation of train operations
- Current train automation systems often rely on predefined rules and signaling logic. However, real-world railway environments can contain unexpected events, degraded conditions, and operational complexity that require more adaptive decision-making.

This project investigates whether Physical AI can support autonomous train driving through simulation-based learning.
-----------------------------------------------------------
# Vision-Language Models (VLMs) for Railway Hazard Detection

**Emerging Technologies and Artificial Intelligence**

## Project Overview

This project explores the potential of Vision-Language Models (VLMs) for railway hazard detection and driver assistance.

VLMs combine visual understanding with natural language processing, allowing AI systems to interpret images alongside text instructions. Their potential applications in railway infrastructure include inspection, maintenance, asset management and safety assistance.

Our team focused on a more specific application: analyzing railway images to identify potentially dangerous situations and generate one of three recommendations: **stop, slow or proceed**.

The project investigates whether pretrained AI models can support railway hazard assessment and examines their performance, limitations and potential future applications.

## Problem and Motivation

Railway environments can contain pedestrians, vehicles and other obstacles that may create safety risks. Identifying these objects is important, but determining whether they represent a danger requires additional interpretation.

VLMs could potentially provide an additional source of information for railway personnel by interpreting visual scenes and supporting hazard assessment.

However, applying these models to safety-critical operations requires reliable detection, careful evaluation and appropriate human oversight.

Our project therefore investigates the capabilities and limitations of VLM-based railway hazard detection through an experimental prototype.

## Dataset and Methodology

We used **RailSem19**, a publicly available dataset containing annotated railway and tram images.

Our prototype processes individual railway images and produces recommendations based on the position of people and vehicles relative to the railway track.

We compared four approaches:

1. **System A — Never Warn:** A baseline that always recommends proceeding.
2. **System B — Segmentation and Rule:** Uses SAM 3 to identify relevant objects and applies a predefined hazard-assessment rule.
3. **System C — VLM:** Uses Qwen3-VL to interpret railway images and generate recommendations.
4. **System C2 — VLM with a Warning Threshold:** Uses Qwen3-VL with a more cautious warning threshold of 11.5%.

The models were used in their pretrained form without additional model training. The experiments were conducted using Google Colab.

## Evaluation and Results

The team evaluated the approaches on **200 test images**, including four situations classified as dangerous under the project's hazard-assessment rules.

The more cautious VLM approach (System C2) identified three of the four dangerous situations, but also generated 28 false alarms among the 196 safe images.

An additional set of 255 practice images was used when selecting the warning threshold, separately from the test images.

These findings demonstrate a trade-off between detecting potential hazards and generating unnecessary warnings.

## Limitations

This project is an early experimental prototype, not an operational railway safety system.

Its main limitations include:

- A small number of dangerous situations in the test set.
- Hazard labels based on team-defined rules requiring expert validation.
- Analysis of individual images rather than continuous video.
- No integration with railway signals or real-time train-control systems.
- Potential errors in visual interpretation and hazard assessment.

The prototype does not autonomously operate or control trains.

## Future Development

Further research could investigate the use of continuous video, more diverse railway data and additional model evaluation.

Potential improvements include railway-specific model adaptation, integration with other sensors, ongoing performance monitoring and human oversight.

These developments would need extensive validation before the system could be considered for real-world railway operations.

## AI Tools and Research

The project used pretrained AI models, including Qwen3-VL and SAM 3. AI coding assistance was also used during the development of the Google Colab notebook, with the team running and reviewing the experimental results.

The team's presentation, contribution map, source list and AI-use documentation provide further information about the project and individual responsibilities.

## References

- Zendel et al. (2019), *RailSem19: A Dataset for Semantic Rail Scene Understanding*.
- Bai et al. (2025), *Qwen3-VL Technical Report*.
- Varghese et al. (2026), research on VLMs in railway asset management.
- Kang et al. (2026), *RAISA*, railway safety guidance research.

Additional sources are documented in the project's source list.
