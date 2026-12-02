# Unified AI Video, Image & Speech API Examples (11 Models, One Key)

OpenAI-compatible REST examples for calling **11 generative media models** behind one API key (`https://jellygen.ai/v1`) and one pay-as-you-go USD balance at **0% markup or below** via [Jellygen AI](https://jellygen.ai).

- [All Models Directory](https://jellygen.ai/models)
- [Live Pricing Table](https://jellygen.ai/pricing)
- [API Documentation](https://jellygen.ai/docs)
- [MCP Server Setup](https://jellygen.ai/docs/mcp)
- [Jellygen vs. fal.ai Comparison](https://jellygen.ai/compare/jellygen-vs-fal-ai)
- [Kling 4.0 API Pricing](https://jellygen.ai/compare/kling-4-api-pricing)
- [Nano Banana 2 vs. Pro API](https://jellygen.ai/compare/nano-banana-2-vs-nano-banana-pro-api)

## Unified Endpoints
- **Video (async):** `POST https://jellygen.ai/v1/videos` -> poll `GET /v1/videos/{id}` (failed runs refunded 100% automatically)
- **Image (sync):** `POST https://jellygen.ai/v1/images/generations`
- **Speech (sync):** `POST https://jellygen.ai/v1/audio/generations`
- **Reference Media:** Pass `images`, `videos`, `audios` arrays and cite `@image1`, `@video1`, `@audio1` in prompts.

## Two-Stage Cost-Saving Pipeline (Cut Video Spend by 65%)
1. **Drafts & A/B Tests:** Use `minimax-h3-turbo` at **$0.025/sec** (480p = $0.125 per 5s clip) or `kling-v4-flash` at **$0.094/sec** (720p).
2. **Hero Renders:** Swap only the `"model"` field to `seedance-2.5` ($0.208/s 720p, **56% cheaper than fal.ai**), `seedance-2.5-unfiltered` ($0.1028/s 480p, 0% markup low-refusal), `kling-v4` ($0.157/s 720p, no $300 official minimum), `minimax-h3` ($0.06/s 768p, **25% below official**), or `magi-2` ($0.08/s 1080p).

## Image & Speech Examples
```bash
# Nano Banana 2 (from $0.045/image, up to 25% cheaper than fal.ai)
curl https://jellygen.ai/v1/images/generations \
  -H "Authorization: Bearer $JELLYGEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "nano-banana-2", "prompt": "Minimalist skincare bottle on travertine stone", "aspect_ratio": "16:9", "n": 1}'

# Fish Audio Drama 3 ($50 / 1M UTF-8 bytes, 0% markup)
curl https://jellygen.ai/v1/audio/generations \
  -H "Authorization: Bearer $JELLYGEN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "fish-drama-3", "prompt": "Fine. I will go, but only this once.", "voice": "a754ca8729d642d9a918a42b5b6a77d1", "emotion": "dry, reluctant", "speed": 1.1}'
```

## Full Model Catalogue (Pay As You Go, No Subscription)
| Model | ID | Starting Rate | Key Highlight |
|---|---|---|---|
| MiniMax H3 Turbo | `minimax-h3-turbo` | **$0.025 / sec** (480p) | 768p $0.04/s, native sound & spoken dialogue |
| MiniMax H3 | `minimax-h3` | **$0.05 / sec** (480p) | 768p $0.06/s (25% below official), 2K $0.13/s |
| Magi 2 | `magi-2` | **$0.08 / sec** (1080p) | Native 1080p, 0% markup |
| Seedance 2.5 | `seedance-2.5` | **$0.0925 / sec** (480p) | 720p $0.208/s (56-58% cheaper than fal.ai) |
| Seedance 2.5 Unfiltered | `seedance-2.5-unfiltered` | **$0.1028 / sec** (480p) | 0% markup, relaxed moderation |
| Kling 4.0 Flash | `kling-v4-flash` | **$0.094 / sec** (720p) | 40% cheaper than Kling 4.0 |
| Kling 4.0 | `kling-v4` | **$0.157 / sec** (720p) | 1080p $0.235/s, no $300 minimum |
| Nano Banana 2 | `nano-banana-2` | **$0.045 / image** (512) | Up to 25% cheaper than fal.ai |
| Nano Banana Pro | `nano-banana-pro` | **$0.134 / image** (1K/2K) | 4K $0.24 (20% cheaper than fal.ai) |
| Fish Audio S2.1 Pro | `fish-s2.1-pro` | **$15 / 1M UTF-8 bytes** | 263 licensed voices + voice cloning |
| Fish Audio Drama 3 | `fish-drama-3` | **$50 / 1M UTF-8 bytes** | Expressive acting cues |
