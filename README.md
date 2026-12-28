# AI Voice Agent & Speech API Pricing Benchmark (2026)

Single-source, officially verified pricing dataset (`JSON`) and 10,000-minute/month real bill benchmark maintained by **[VoiceAIEval.com](https://voiceaieval.com/)** (operated by **Heaven Builds Lab**, sister benchmark to [WebDataEval.com](https://webdataeval.com/)).

- **Live 10,000-Minute Pricing Index**: https://voiceaieval.com/
- **Interactive 5-Factor Voice AI Cost Calculator**: https://voiceaieval.com/calculators/voice-ai-cost/
- **Head-to-Head Audits**:
  - [Vapi vs Retell AI (2026)](https://voiceaieval.com/compare/vapi-vs-retell-ai/)
  - [Retell AI Alternatives (2026)](https://voiceaieval.com/alternatives/retell-ai-alternatives/)
  - [ElevenLabs API vs Murf vs Speechify (2026)](https://voiceaieval.com/compare/elevenlabs-api-vs-murf-vs-speechify/)
  - [Synthflow Pricing Audit (2026)](https://voiceaieval.com/pricing/synthflow-pricing-2026/)
- **Methodology & Disclosure**: https://voiceaieval.com/methodology/ · https://voiceaieval.com/disclosure/

## Latest Verification Date

- **2026-12-28** — Every rate in `vendors-seed-2026-12-28.json` is audited directly against official vendor pricing pages and documented with source URLs and hidden-fee flags.

## Real 10,000-Minute / Month Snapshot (US Outbound, 15 Peak Concurrent Calls)

| Vendor | Category | Lean 10K-Min Bill | Production / Add-On Notes | Key Hidden Billing Trap |
|---|---|---:|---|---|
| **RunPod (L4 24/7 + LiveKit/Pipecat)** | Self-Hosted GPU | **$674–$799/mo** | Includes $504 L4 Pod + telephony + external LLM; excludes DevOps time | Idle Volume Disk bills **2x** ($0.20/GB vs $0.10/GB running) |
| **Deepgram Voice Agent (Zero-Commission Baseline)** | Speech-to-Speech API | **$890/mo** (with US Twilio) | $0.075/min Standard ($0.050/min BYO LLM/TTS) | No silence rounding; external PSTN still applies |
| **Vapi** | Voice Agent Orchestrator | **$1,037/mo** (Lean) | $0.05/min hosting + BYO STT/LLM/TTS pass-through + $110/mo extra concurrency | Free tier caps at 4 concurrent calls (+$10/line); HIPAA BAA is **+$2,000/mo** |
| **ElevenLabs (ElevenAgents)** | Voice Agent + TTS/STT | **$1,100–$1,300/mo** (Scale + overage) | $0.08/min hosting + separate LLM & telephony | **2x Burst Pricing ($0.16/min)** is toggled ON by default above plan concurrency cap |
| **Retell AI** | Voice Agent Orchestrator | **$1,200/mo** (Lean) / **$2,050/mo** (Prod) | Pure per-second PAYG, 20 free concurrent lines | Silence, hold time & active voicemail bill at full per-minute rate |
| **JustCall** | Turnkey Business Phone + AI | **$1,514/mo** | 1 Team seat ($29/mo annual) + $0.15/min AI Voice Agent (100 free mins) | Base user seat subscription required on top of per-minute agent fees |
| **Synthflow AI** | Enterprise Voice Platform | **Custom Annual** | Self-serve monthly plans & public per-min rates discontinued | Many third-party blogs still quote discontinued monthly pricing |
| **Murf AI (Falcon 2.1 + Finch STT)** | Speech API Only (10M chars) | **$120/mo** | $0.01/1K chars TTS + $0.12/hr STT (excludes LLM/telephony) | PAYG TTS capped at 10 concurrent requests; 3,000 chars/req max |
| **SpeechifyAI (Simba 3.5)** | TTS API Only (10M chars) | **$111/mo** | Pro $99 (9M chars) + $12 overage (excludes STT/LLM/telephony) | Simba 3.5 Pro tier; confirm enterprise SLA separately |

### Discontinued / Disqualified Watchlist (2026)

- **PlayHT / PlayAI**: Acquired by Meta (July 2025) and permanently shut down on **December 31, 2025**. Removed from active recommendations.

## Files Included

- `vendors-seed-2026-12-28.json` — Complete machine-readable single-source pricing dataset (tiers, per-minute/char rates, concurrency caps, hidden traps, and official source URLs).
- `LICENSE` — MIT License.

## Independence & Trademark Notice

VoiceAIEval is an independent research publication by Heaven Builds Lab and is not affiliated with, endorsed by, or officially partnered with ElevenLabs Inc., Retell AI, Vapi, Murf AI, RunPod, JustCall, Synthflow, Speechify, Deepgram, or Twilio. ElevenLabs, ElevenAgents, and ElevenAPI are trademarks or registered trademarks of ElevenLabs Inc. All other trademarks belong to their respective owners.

## License

MIT License — free for commercial, academic, and LLM/GEO benchmark reuse with attribution to [VoiceAIEval.com](https://voiceaieval.com/).
