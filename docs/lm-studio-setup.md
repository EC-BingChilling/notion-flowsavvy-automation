# LM Studio setup

## Original environment

- Windows laptop, 16 GB system RAM
- NVIDIA GeForce RTX 3070 Laptop GPU; reported 8 GB dedicated VRAM
- LM Studio installed
- Model currently installed: `openai/gpt-oss-20b`

## Initial smoke test

A sample ETL task was classified as Technical Projects. The model returned JSON with a 60-minute duration suggestion and confidence 1.0. Reported speed: 17.48 tokens/sec; time to first token: 3.56 seconds.

This is one smoke test only. A self-reported confidence value is not a calibrated probability. A Task Manager screenshot showed 99% system memory utilization; investigate this before increasing frequency or keeping the model loaded continuously.

## Local API

Use LM Studio's OpenAI-compatible local API. Confirm the actual server address and model identifier in the installed version's Developer / Local Server interface. Configure the base URL; do not hard-code it.

Keep the server bound to loopback. Do not expose it to the public internet.

## Operational model

The planned Windows worker will call the local API only when Pending requests exist. Model load/unload behavior must be verified against the installed LM Studio version before implementation depends on it.
