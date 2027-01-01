# AI Voice Agent & Speech API Pricing Benchmark (2027)

Single-source, officially verified **public pricing dataset (`JSON`)** and 10,000-minute/month real bill benchmark maintained by **[VoiceAIEval.com](https://voiceaieval.com/)** (operated by **Heaven Builds Lab**, sister benchmark to [WebDataEval.com](https://webdataeval.com/)).

> **Independent Affiliate Disclosure**: VoiceAIEval (operated by Heaven Builds Lab) is an independent publisher and independent affiliate participant—including the ElevenLabs Creator Affiliate Program and Vapi's Tolt program. Outbound vendor links on VoiceAIEval.com (`/go/*`) may earn us a referral commission at no extra cost to you. All tables below are modeled strictly from publicly posted vendor pricing documentation (not customer invoices or vendor-endorsed quotes).

- **Live 10,000-Minute Pricing Index**: https://voiceaieval.com/
- **Client-Side 5-Factor Voice AI Cost Calculator (`#hash` privacy)**: https://voiceaieval.com/calculators/voice-ai-cost/
- **Head-to-Head & Pricing Audits**:
  - [Best AI Voice Generators (2027)](https://voiceaieval.com/best/ai-voice-generators/)
  - [Best AI Receptionists (2027)](https://voiceaieval.com/best/ai-receptionists/)
  - [ElevenLabs Pricing & Plan Finder (2027)](https://voiceaieval.com/pricing/elevenlabs/)
  - [Retell AI Pricing & Stack Calculator (2027)](https://voiceaieval.com/pricing/retell-ai/)
  - [Best ElevenLabs Alternatives (2027)](https://voiceaieval.com/alternatives/elevenlabs/)
  - [Vapi Pricing Audit (2027)](https://voiceaieval.com/pricing/vapi/)
  - [Vapi vs Retell AI (2027)](https://voiceaieval.com/compare/vapi-vs-retell-ai/)
  - [Retell AI Alternatives (2027)](https://voiceaieval.com/alternatives/retell-ai-alternatives/)
  - [ElevenLabs API vs Murf vs Speechify (2027)](https://voiceaieval.com/compare/elevenlabs-api-vs-murf-vs-speechify/)
  - [Synthflow Pricing Audit (2027)](https://voiceaieval.com/pricing/synthflow/)
- **Methodology & Disclosure**: https://voiceaieval.com/methodology/ · https://voiceaieval.com/disclosure/

## Verification & Dataset Fingerprint

- **Latest Verification Date**: `2026-12-28`
- **Public Projection SHA-256** (`vendors-seed-2026-12-28.json`): `24f77bdbb7fb83b24cdcd7bb9fd47c9b9ba0305c8385984e7427c0cfecd5806f`
- **Privacy / Sanitization**: Exported via a strict recursive public-field allowlist (`public-pricing-only/v2-recursive-allowlist`); internal operational/affiliate portal metadata and unknown fields are excluded.

## 1. Full-Stack Voice Agent Platforms — 10,000 Effective Min/Mo (US Outbound Telephony)

All totals below are generated directly from `site/src/lib/pricing-core.mjs` on identical US outbound telephony:

| Platform | Scope | `S15-LEAN-OUT-0S` (15L, 0% sil) | `S20-LEAN-OUT-0S` (20L, 0% sil) | `S20-PROD-OUT-15S` (20L, +15% sil) | Key Billing Rule / Caveat |
|---|---|---:|---:|---:|---|
| **Vapi** | Hosted (BYO pass-through) | **$1,037.00** | **$1,087.00** | **$1,772.35** | 4 free lines (Core $29 + $10/line extra optimized); HIPAA BAA +$2,000/mo |
| **Retell AI** | Hosted (All-in PAYG) | **$1,200.00** | **$1,200.00** | **$2,357.50** | 20 free lines; Production includes KB + denoising + PII ($0.020/min) + ElevenLabs v4 Turbo ($0.080/min); silence billed |
| **ElevenLabs (ElevenAgents)** | Hosted (Plan + overage) | **$1,099.96** | **$1,099.96** | **$1,494.96** | Default 2x burst ($0.16/min) up to 3x non-enterprise cap (Pro 60 / Scale 90 / Business 120); >10s continuous silence gets 95% discount; LLM/PSTN billed separately |
| **Deepgram Voice Agent (Ref)** | Hosted (Non-affiliate ref) | **$890.00** | **$890.00** | **$1,023.50** | Bills by WebSocket connected duration (10k + 25% = 12,500 WS min = **$1,112.50** US outbound) |
| **RunPod (L4 24/7 + LiveKit/Pipecat)** | **Raw Cloud Only (No DevOps)** | **$728.70** | **$728.70** | **$842.20** | 1x L4 ($503.70) + 50GB running disk ($5; idle volume bills 2x at $0.20/GB) + US outbound Twilio ($0.014/min) + external LLM; 25 lines/L4 unbenchmarked assumption; excludes DevOps |
| **JustCall AI Voice Agent** | Quote Required (Excluded) | **Quote required** | **Quote required** | **Quote required** | Team requires >=2 seats ($58/mo annual); $0.15/min is volume floor ($0.99/min PAYG overage; 100-min shared trial requires activation) |
| **Synthflow AI** | Enterprise Annual Only | **Quote required** | **Quote required** | **Quote required** | Discontinued legacy self-serve monthly plans ($29-$450) and free trials |

## 2. Concurrency Step-Ups & Exact RunPod Break-Even Snapshots (US Outbound, Lean, 0% Silence)

| Scenario ID | Peak Lines | Retell AI | Vapi (Core Opt.) | ElevenAgents (15% Burst Assump.) | RunPod Raw Cloud | Exact Break-Even vs Retell (Raw Cloud / +$2.5k DevOps) |
|---|---:|---:|---:|---:|---:|---|
| `S15-LEAN-OUT-0S` | 15 | $1,200.00 | $1,037.00 | $1,099.96 (scale) | $728.70 (1x L4) | 5,191 / 30,702 eff. min/mo |
| `S20-LEAN-OUT-0S` | 20 | $1,200.00 | $1,087.00 | $1,099.96 (scale) | $728.70 (1x L4) | 5,191 / 30,702 eff. min/mo |
| `S25-LEAN-OUT-0S` | 25 | $1,240.00 | $1,137.00 | $1,099.96 (scale) | $728.70 (1x L4) | 4,783 / 30,293 eff. min/mo |
| `S26-LEAN-OUT-0S` | 26 | $1,248.00 | $1,147.00 | $1,099.96 (scale) | $1,237.40 (2x L4) | 9,892 / 35,403 eff. min/mo |
| `S45-LEAN-OUT-0S` | 45 | $1,400.00 | $1,337.00 | $1,219.96 (scale) | $1,237.40 (2x L4) | 8,341 / 33,852 eff. min/mo |

*(Production 15-line zero-silence reference `S15-PROD-OUT-0S`: Retell $2,050.00, Vapi $1,508.00, ElevenAgents $1,299.96, RunPod Raw Cloud $798.70.)*

## 3. Pure Speech APIs — Split TTS vs STT (10,000 Min ≈ 10M Characters)

| Speech API | TTS (10M chars) | STT (166.7 hrs) | Combined | Key Limits / Notes |
|---|---:|---:|---:|---|
| **Murf AI (Falcon 2.1 TTS + Finch STT)** | $100.00 | $20.00 | **$120.00 (TTS + STT)** | PAYG TTS cap: 10 concurrent (3000 chars/req max); higher concurrency requires confirmation. |
| **SpeechifyAI (Simba 3.5 TTS Only)** | $110.10 | Not included | **$110.10 (TTS only)** | USD balance model: Free ~333K, Starter $10 (~1.3M), Pro $99 (~9M), Scale $499 (~59.8M). Excludes STT (Homer dictation bills separately at $0.27–$0.45/hr). |
| **ElevenLabs API (Turbo / Flash + Realtime STT)** | $400.00 | $36.67 | **$436.67 (TTS + STT)** | Flash/Turbo TTS + Realtime STT (billed separately); keyterm prompting adds +$0.05/hr on STT. |
| **ElevenLabs API (Standard Multilingual + Realtime STT)** | $800.00 | $36.67 | **$836.67 (TTS + STT)** | Standard Multilingual TTS + Realtime STT (billed separately); unused monthly paid credits expire on downgrade/cancel. |
| **Deepgram (Aura-2 TTS + Nova-3 STT · Ref)** | $300.00 | $48.00 | **$348.00 (TTS + STT)** | Non-affiliate benchmark; $200 free credit; TTS and STT billed separately; standalone STT audio-processing rates differ from Voice Agent WS billing. |

## Discontinued Watchlist (2027)

- **PlayHT / PlayAI**: Acquired by Meta (July 2025) and permanently shut down on **December 31, 2025**. Removed from active recommendations.

## Files Included

- `vendors-seed-2026-12-28.json` — Sanitized public-only single-source pricing dataset (`public-pricing-only/v2-recursive-allowlist`).
- `LICENSE` — MIT License.

## Independent Affiliate & Trademark Attribution

ElevenLabs and the ElevenLabs logo are registered trademarks or trademarks of ElevenLabs, Inc. Used with permission. VoiceAIEval (operated by Heaven Builds Lab) is not sponsored by, endorsed by, or affiliated with ElevenLabs except as an independent participant in the ElevenLabs Creator Affiliate Program.

All other trademarks—including Retell AI, Vapi, Murf AI, RunPod, JustCall, Synthflow, Speechify, Deepgram, and Twilio—belong to their respective owners.

## License

MIT License — free for commercial, academic, and benchmark reuse with attribution to [VoiceAIEval.com](https://voiceaieval.com/).
