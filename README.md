# Bibhanshu Raj

**Computer Science at BITS Pilani, 2027 · Building real-time voice agents and LLM systems**

I build streaming, tool-using AI systems — with a focus on the parts that decide whether they work outside a demo: turn-taking, interruption, latency, failure recovery and evaluation.

[Portfolio](https://raj-gg.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bibhanshu-raj-64b547283/) · [Twitter](https://twitter.com/bibhanshuraj19)

<img src="voice.svg" alt="Voice waveform">

## Selected work

### [VoiceAgent](https://github.com/bibhanshuraj19/VoiceAgent)

A real-time Hindi/English voice assistant that orchestrates three providers: **Deepgram** for streaming speech recognition, **Llama 3.3 70B on Nebius** for reasoning and tool use, and **ElevenLabs** for streaming speech synthesis.

It supports barge-in interruption, sentence-by-sentence spoken replies, Hindi written in Latin script, and booking, moving or cancelling Google Calendar events by voice — with confirmations generated from the actual Calendar API result rather than the model's claim.

### [Speculative Sampling Replication](https://github.com/bibhanshuraj19/Research-Paper-2302.01318v1-)

A local replication of Chen et al.'s _Accelerating Large Language Model Decoding with Speculative Sampling_ (arXiv:2302.01318).

Implements autoregressive decoding, speculative sampling and the modified rejection step, with unit tests and a total-variation-distance check verifying that the speculative output preserves the target model's distribution.

### [Raj.gg](https://github.com/bibhanshuraj19/Raj.gg)

My TypeScript and Next.js portfolio, with interactive project demos and a custom WebGL 2 renderer for its 3D scenes.

## Current focus

- **Multilingual voice** — Hindi/English conversation, including code-switching and Roman Hindi.
- **Voice-agent reliability** — interruption handling, streaming boundaries, retries and honest failure reporting.
- **LLM inference** — decoding algorithms, draft/target-model trade-offs and distribution-preserving acceleration.
- **Evaluation** — measuring latency, task completion and output correctness instead of relying on demo impressions.

## Tools I work with

Python · TypeScript · FastAPI · Next.js · Deepgram · ElevenLabs · Hugging Face · LangChain · FAISS

<!--
Before adding tools or employers here, link the evidence.
For example, if the Sarvam AI, NeMo Guardrails/RAGAS, PostgreSQL or Docker
work is from an internship or private project, say where and what you built:
"At <organisation>, I built <system> using <tools>, which <measurable result>."
A bare list of technologies reads as a claim; a linked result reads as proof.
-->

---

_optimize your code, not your ego_
